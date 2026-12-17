# NEXUS AI — Browser Edition

## What this is
A browser-based local-inference AI starter app. It uses Transformers.js in Chrome and the
`onnx-community/Qwen2.5-0.5B-Instruct` model in 4-bit quantization. No AI API key or paid
chat-completions provider is used.

## Important reality check
- The first launch downloads the Transformers.js runtime and model files from jsDelivr and
  Hugging Face. These are model/runtime downloads, not an AI chat API.
- If your school blocks either host, model loading will fail. Do not try to bypass school
  network restrictions; ask whether those educational downloads are permitted.
- The browser caches downloaded model assets, but this starter does not guarantee fully
  offline operation on every Chrome configuration.
- A 0.5B model is intentionally small for an 8 GB RAM laptop with integrated graphics.
  It is much less capable than ChatGPT and may be slow on CPU/WASM.
- This project is not a trained-from-scratch model. It is your own app running open model
  weights locally in the browser.

## Run it
### Recommended: Replit
1. Create a new Replit project.
2. Choose a static HTML/CSS/JS project (or import these files).
3. Put `index.html` at the project root.
4. Run/preview the project. Open the HTTPS preview in Chrome.
5. Press **Load AI model** and wait for the initial download.

### Local file
Opening `index.html` directly with `file://` may fail because browsers restrict JavaScript
module imports from local files. This project is designed to run from an HTTPS website
such as your Replit preview, not as an executable or installer.

## Files
- `index.html` — complete NEXUS interface and browser-side inference code.
- `README.md` — setup and limitations.

## Privacy
Prompts are passed to the model in the browser after the model is downloaded. The model
and runtime are downloaded from their respective hosts on first use. Chat history is stored
in this browser's localStorage. Do not use this on a shared computer if you need private
history; clear the browser's site data when finished.
