# Pocket Bot — GitHub Pages edition

This static edition of Pocket Bot preserves the ten-bot crew, JimBob, individual jobs and prompts, project memory, automatic Qwen 3B initialization, and download diagnostics. No API key, server application, or build process is required.

## Publish

1. Extract the ZIP.
2. Upload **all extracted contents** to the root of your GitHub repository, including `index.html`, the entire `assets/` directory, and `.nojekyll` (if your file manager hides it, create that empty file in the repository).
3. In the repository, choose **Settings → Pages → Build and deployment**.
4. Select **Deploy from a branch**, select your default branch (usually `main`) and **/(root)**, and save.
5. Open the HTTPS Pages URL shown by GitHub once deployment finishes.

Do not upload only the ZIP or only `index.html`; the website needs its assets. All asset URLs are relative, so the site works at a user site or a project subdirectory.

## Model loading

The WebLLM 0.2.89 runtime (6.8 MB) and the default Qwen 3B f16 WebGPU binary (6.4 MB) are served by your own Pages site and can be cached independently. Qwen's model weights and configuration remain at the official Hugging Face model repository; the first model load requires internet access and may use several GB of storage. Other model choices may need their matching WebGPU binary from the official source. Site visitors run inference on their own device.

Use Chrome or Edge with WebGPU and hardware acceleration enabled. If loading fails, expand **Download diagnostics** and use **Check download connection**. Do not run this edition by double-clicking its HTML; use GitHub Pages or a local static server (for example, `python -m http.server 8000` from the extracted directory, then open `http://localhost:8000/`).

Projects and conversations are stored in browser local storage. They are not shared between visitors or automatically transferred from the standalone file to the GitHub site. The admin code is a client-side UI lock, not a secure access-control system. Do not use it to protect secrets or sensitive data on a public website.

## Upstream components

- WebLLM 0.2.89: https://github.com/mlc-ai/web-llm (Apache-2.0 license in `assets/LICENSE-WebLLM.txt`).
- Compiled Qwen WebGPU library: https://github.com/mlc-ai/binary-mlc-llm-libs (official MLC AI binary, v0_2_87/base).
- Model weights: https://huggingface.co/mlc-ai/Qwen2.5-3B-Instruct-q4f16_1-MLC

GitHub Pages instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
