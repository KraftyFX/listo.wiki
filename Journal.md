

# webm
* Variable frame rate format
* Variable video quality format
* **Conclusion:** Can't reliably surface the quality nor manipulate the video based on frame rate.  You can only work with timestamps which will always be an approximation.

# DOM
* `VideoElement` is very bare bones. It exposes little more than what you typically see on a standard video player. 
  - Most operations and event raises are relatively slow. It takes some time before important data like the `currentTime` or `duration` values are available. `duration` has its own dedicated event for when its available and might not raise until the video is playing AND near the end. The native video player controls might show it long before the event raises which is annoying.
  - During live viewing the duration is `Infinity`.  The current time can be used as a fairly reliable proxy but is only available when in play mode.
  - `play()` and `pause()` are async. If you call them in quick succession errors will get thrown. Waiting until `pause` and `play` events are reaised helped reduce the timing errors here but can still happen.  This still needs more work though.
* `MediaRecorder` is also very bare bones and poorly documented.
  - When you start recording the first chunk of data provided in `ondataavailable` contains special headers to play the video.  All successive events are incremental chunks. This makes it impractical to record the last N seconds of video without doing something silly like maintaining parallel recordings.
  - Saving videos in N second segments was also a pain. Calling `start(timeslice)` to only capture N seconds of video then immediately stopping seemed like a good idea at first but it's not a guarantee and you can't reliably predict how many times `ondataavailable` will get raised.  Setting a timer to call `stop()` and `start()` seemed to be the most reliable technique.
* **Conclusion:**  Time is not reliably available. Will need to approximate start times and durations here and there. Some video data will get lost during recording.  The UX needs to be managed around this.
