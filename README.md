# Live object finder

Open the page on a phone, tap **Start camera** and point the camera at anything. It finds
and outlines 380 kinds of everyday objects, live:

**https://kevinv01.github.io/live-object-finder/**

- Everything runs in your browser. The video is never uploaded.
- Model: YOLOE-26s-seg (Ultralytics), with a fixed list of 380 object names built in,
  exported to ONNX with a variable input size. Phones whose GPU supports half precision
  download `yoloe26s-seg-fp16.onnx` (21 MB); all others download the fp32 file (42 MB).
- Speed: **Fast / Balanced / Best** set the input's long side to 320 / 480 / 640 px, keeping
  the camera's own shape. Balanced is the default; it drops to Fast automatically if it
  takes over 90 ms per frame. Turning masks off skips the mask output entirely.
- Runtime: ONNX Runtime Web. It uses WebGPU when the browser supports it (Chrome, and Safari
  on iOS 26 or later) and WebAssembly otherwise. `coi-serviceworker.min.js` enables
  multi-threaded WebAssembly on GitHub Pages.
- No camera, or the camera is blocked? Use **Use a photo** instead.

Licence: the model and Ultralytics code are AGPL-3.0, so this project is AGPL-3.0 too.
`coi-serviceworker` is MIT.
