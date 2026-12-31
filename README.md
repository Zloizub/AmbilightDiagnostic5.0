# Haier Ambilight Diagnostic 0.5
- Capture reduced to 128x72.
- Processing capped at one frame per 100 ms (maximum 10 processed frames/second).
- Zone averaging samples every third pixel.
- Last frame and 138 RGB values stay in RAM; one snapshot is written only when capture freezes.

Open in Android Studio with JDK 17 and Android SDK 35, then Build > Build APK(s). This archive is source code, not a prebuilt APK, and has not been compiled or tested on the physical TV.

Test: start capture, approve permission, open YouTube for 1–2 minutes, return to this app, then photograph the saved frame, FPS and zone colors. The cap reduces our processing work, but Android's underlying screen mirroring still has a cost. If playback stutters badly, stop capture.
