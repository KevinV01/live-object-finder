# Live object finder

Open the page on a phone, tap **Start camera** and point the camera at anything. It finds
and outlines 380 kinds of everyday objects, live:

**https://kevinv01.github.io/live-object-finder/**

- Everything runs in your browser. The video is never uploaded.
- Model: YOLOE-26s-seg (Ultralytics), with a fixed list of 380 object names built in,
  exported to ONNX (42 MB, downloaded once).
- Runtime: ONNX Runtime Web. It uses WebGPU when the browser supports it (Chrome, and Safari
  on iOS 26 or later) and WebAssembly otherwise. `coi-serviceworker.min.js` enables
  multi-threaded WebAssembly on GitHub Pages.
- No camera, or the camera is blocked? Use **Use a photo** instead.

Licence: the model and Ultralytics code are AGPL-3.0, so this project is AGPL-3.0 too.
`coi-serviceworker` is MIT.
