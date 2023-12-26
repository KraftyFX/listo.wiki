Before building Listo I had no experience working the HTML5 media API's or video in general. This page contains what I learned along the way.

# webm
* Variable frame rate
* Variable video quality

# Browser
* `VideoElement` is a very bare bones class. It exposes little more than what you typically see on a standard video player. 
  - Most operations and event raises are relatively slow. It takes time before important properties like the `currentTime` or `duration` have usable values. `duration` has a special `durationchange` event.  If there's duration data in the video then it might raise relatively early after loading; otherwise, it won't raise until video is playing AND near the end.   Also, the native video player controls might show duration values long before the event raises which is super annoying.
  - During live stream viewing `duration` is `Infinity` which makes sense but sometimes a value is needed. The `currentTime` property can be subtracted from `new Date()` in the `update time` event to get a real duration; however, it's not stable.  From testing I saw it off by as much as a second.
  - If you call `play()` and `pause()` in quick succession, documented errors will get thrown.  Waiting until `pause` and `play` events are raised before continuing helps but still happens too often.  This is extremely problematic when playing segments back to back.  The moment of transition can randomly fail.  Try/catch the exception and retrying the operation doesn't seem to alleviate this.  The follow up call to `play()` or `pause()` in the `catch` block acts like a no-op even when invoked from a timeout.  [Heuristics](https://stackoverflow.com/questions/36803176/how-to-prevent-the-play-request-was-interrupted-by-a-call-to-pause-error) can be used to get this under control.
    - It's possible to set `currentTime` to something invalid like a moment where there's no video.  This can happen if you have a timeline with egregiously wrong approximated values and you click somewhere on the timeline. If the player is in that state and call `play()` it puts the player in an invalid state without error.  If you call `pause()` an error gets raised that `play()` was interrupted by `pause()`.  Resetting the player to a valid time seems to fix it but detecting this error state can be tricky.
  - A feature of this app is to control the playback rate forwards and backwards.  The `playbackRate` property only works forwards and limits you to a speed where audio can be reasonably heard (2x). This makes it impractical to use for the app.
* `MediaRecorder` is poorly documented.
  - When you start recording the first chunk yielded in `ondataavailable` contains special headers making the data playable  All successive events are raw video.  This makes it impossible to make a recording that tracks the last N seconds without using a tool like `ffmpeg`.
* Chrome's video player has its own idiosyncrasies.  When it loads a video through the `src` attribute set to a protocol url (e.g. `listo://`) it doesn't pull the whole file.  It fetches enough data to start rendering something and holds the connection open until more data is needed.  You can work around this by calling `fetch()` and converting it with `URL.createObjectURL()`. 
# dayjs
* Discovered a painful bug. `dayjs().add(dayjs.duration({ seconds 1.5 }))` rounds up to the nearest second.  `dayjs().add(dayjs.duration({ seconds 1.5 }).asSeconds(), 'seconds')` works though. Not worth switching to a new library for it.


# Conclusions
  - `currentTime` and `duration` are not reliably available. Need to approximate both at first and patch any data structures that require them once reliable values are available. Some video data will get lost during recording and the UX needs to account for this.
  - You can't navigate the video based on frame rate.  You have to work with timestamps which will always be an approximation of where you want to be.
  - Video playback is unpredictable and will require timeouts, careful ordering of events, heuristics or simply ignoring consistency checks at times to work around.
  -   Since the `playbackRate` has tight limits and only works one way, the behavior will have to be implemented by hand.