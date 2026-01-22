Original author of the project — Tomáš Hetmer (2014).
Restored by felix – 29.11.2025

What was done:

Created a bat file to launch the local server: 
@echo off 
python -m http.server 8080
 pause

Audio loader update (BufferLoader): 
 -Transport replacement - previously: XMLHttpRequest with responseType = "arraybuffer". Now: fetch(url).then(r => r.arrayBuffer()).
 -Decoding - previously: context.decodeAudioData(arrayBuffer, successCb, errorCb). Now: context.decodeAudioData(arrayBuffer).then(buffer). 
 -Error handling - added .catch(error) and detailed logs (status, Content‑Type, buffer size). 
Result — modern, promise‑based code compatible with current browsers.

Changes in the second file (sprach.js): 
- Audio initialization - preserved compatibility with AudioContext / webkitAudioContext. 
 -Source start - previously: source.start ? source.start(time) : source.noteOn(time). Now: always source.start(time) (deprecated noteOn removed). 
-Explicit variables -added var for call and body to avoid creating unnecessary globals. 
 Connection - source - destination, optionally through GainNode for volume control.

Diagnostics and robustness: 
- Network check: status 200, type audio/wav, not 0 B, correct path. 
- Paths and working directory: server must be launched in the folder with index.html; ./sounds/... resolves correctly. 
- Audio activation: if necessary - context.resume() on first click/keydown to bypass auto‑blocking. 
- Cache and filename case: disable cache in DevTools; check exact file names.

Optional: replace the voice pack - put wav audio files in the sounds folder, rename accordingly. Before reverting or switching to another pack — browser cache reset is required.