Before building Listo I had no experience working the HTML5 media API's or video in general. This page contains what I learned while building this app and how I rationalized various design and engineering choices.

# webm
* Variable frame rate
* Variable video quality

# Browser
* `VideoElement` is very bare bones. It exposes little more than what you typically see on a standard video player. 
  - Most operations and event raises are relatively slow. It takes some time before important data like the `currentTime` or `duration` values are available. `duration` has its own dedicated event for when its available and might not raise until the video is playing AND near the end. The native video player controls might show it long before the event raises which is annoying.
  - During live viewing the duration is `Infinity`.  The current time can be used as a fairly reliable proxy but is only available when in play mode.
  - Issues with `play()` and `pause()`.  
    - If you call them in quick succession errors will get thrown. Waiting until `pause` and `play` events are raised before continuing helps reduce the timing errors here but still happen.  This is extremely problematic when playing segments back to back. The moment of transition can randomly fail.  Try/catch the exception and retrying the operation doesn't seem to work either.  The follow up call to `play()` or `pause()` in the `catch` block acts like a no-op even when invoked from a timeout.
    - It's possible to set `currentTime` to something invalid like a moment where there's no video.  If you call `play()` at that moment the player gets in an invalid state without error.  If you call `pause()` an error gets raised that `play()` was interrupted by `pause()`.
  - A feature of this app is to control the playback rate forwards and backwards.  The `playbackRate` property only works forwards and limits you to a speed where audio can be reasonably heard (2x).
* `MediaRecorder` is poorly documented.
  - When you start recording the first chunk of data provided in `ondataavailable` contains special headers required to play the video.  All successive events are part of the video. This makes it impractical to record the last N seconds of video without doing something silly like maintaining parallel recordings that are staggered from each other.
  - Saving videos in N second segments is also a pain. Calling `start(timeslice)` to capture N seconds of video then immediately stopping seemed like a good idea at first but `ondataavailable` gets raised unpredictably the first few times before getting into a steady rhythm. When this gets wired to ElectronJS this will probably be okay.  It just depends on the playback behavior when working with a URL vs the `srcObject` property.
* Chrome's video player has it's own idiosyncrasies.
  - As the live feed is being recorded it's written to disk via the electron's IPC api.  It is loaded into the `<video />` tag via the `src` attribute using a custom protocol handler, `listo://`.  When a video is loaded it gets a snapshot of the live recording at that moment in time.  Whenever something more recent is needed the URL has to be cache busted.  Interestingly, somehow chrome can detect that the same video is getting loaded over and over again.  When it notices this it arbitrarily decides to streaming the file instead of closing the connection.  There could be an interaction with nodejs as it's reading a file that's continually growing but hard to say.  When the player gets into this mode you can't seek within the video anymore therefore jump to time and scrubbing no longer work.  This is bad.
# dayjs
* Discovered a painful bug. `dayjs().add(dayjs.duration({ seconds 1.5 }))` rounds up to the nearest second.  `dayjs().add(dayjs.duration({ seconds 1.5 }).asSeconds(), 'seconds')` works though. Not worth switching to a new library yet.


# Conclusions
  - `currentTime` and `duration` are not reliably available. Need to approximate both at first and patch any data structures that require them once reliable values are available. Some video data will get lost during recording and the UX needs to account for this.
  - Can't reliably surface the quality nor manipulate the video based on frame rate.  You have to work with timestamps which will always be an approximation.
  - Video playback is unpredictable and will require timeouts, careful ordering of events, or simply ignoring consistency checks (i.e. hacks) to work around.
  -   Since the `playbackRate` has tight limits and only works one way, the behavior will have to be implemented by hand.