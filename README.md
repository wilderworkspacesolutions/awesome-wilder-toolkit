# Awesome Wilder Toolkit

The free, open-source tools behind [Wilder Workspace Solutions](https://wilderworkspacesolutions.com/libraries/open-source/): the automation pipelines, 24/7 radio streams, videos, games and desktop apps. 64 tools in 4 groups.

None of this is my code. These are other people's projects, credited and linked, with a note on what each one does for me. Licences are as shown on each repository when the list was checked; confirm on the project's own page before you ship with it.

Browse it with filters and search: https://wilderworkspacesolutions.com/libraries/open-source/

## Contents

- [Video, audio and voice](#video-audio-and-voice)
- [Local AI and images](#local-ai-and-images)
- [Automation and publishing](#automation-and-publishing)
- [Game and app dev](#game-and-app-dev)

## Video, audio and voice

Rendering, streaming, speech and sound.

| Tool | What it does | How I used it | Licence |
| --- | --- | --- | --- |
| [FFmpeg](https://github.com/FFmpeg/FFmpeg) | The command line tool for converting, cutting, mixing and streaming video and audio. | Renders every video and runs the 24/7 Vibehenge radio streams, one long ffmpeg process per station. | LGPL-2.1+ (some parts GPL) |
| [Kokoro](https://github.com/hexgrad/kokoro) | A small, fast text to speech model with natural voices. | Local narration voices, no cloud TTS bill. | Apache-2.0 |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper) | Whisper speech recognition rebuilt on CTranslate2, several times faster. | Word timings for captions, straight from the narration audio. | MIT |
| [Chatterbox](https://github.com/resemble-ai/chatterbox) | Open text to speech with emotion control. | A second, more expressive voice engine for talking avatar clips. | MIT |
| [LatentSync](https://github.com/bytedance/LatentSync) | Lip sync built on a latent diffusion model. | Matches an avatar's mouth to generated speech. | Apache-2.0 |
| [librosa](https://github.com/librosa/librosa) | Audio and music analysis for Python. | Checks that lip movement and audio stay in step. | ISC |
| [python-soundfile](https://github.com/bastibe/python-soundfile) | Read and write sound files from Python using libsndfile. | Writes the WAV files that come out of the voice models. | BSD-3-Clause |
| [lamejs](https://github.com/zhuker/lamejs) | An MP3 encoder written in JavaScript. | Encodes game music to MP3 for the browser build of Desktop Halfpipe. | LGPL-3.0 |

## Local AI and images

Models that run on one PC, plus image processing.

| Tool | What it does | How I used it | Licence |
| --- | --- | --- | --- |
| [Ollama](https://github.com/ollama/ollama) | Runs open language models locally with one command. | Drafts, captions and image checks, all on my own GPU. | MIT |
| [Qwen3](https://github.com/QwenLM/Qwen3) | Alibaba's open language model family. | The everyday writing model, run through Ollama. | Apache-2.0 (open weights) |
| [Qwen3-VL](https://github.com/QwenLM/Qwen3-VL) | The vision version of Qwen3: it reads images. | Looks at each generated stock image and rejects the bad ones. | Apache-2.0 |
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | A node graph app and API for diffusion image models. | Runs the image workflows headless from Python scripts. | GPL-3.0 |
| [Stability AI generative models (SDXL)](https://github.com/Stability-AI/generative-models) | Reference code for Stable Diffusion XL. Model weights carry their own licence. | The base image model behind stock and brand art. | MIT (code) |
| [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) | Image upscaling and restoration. | Upscales images to stock agency sizes. | BSD-3-Clause |
| [Diffusers](https://github.com/huggingface/diffusers) | Hugging Face's library for diffusion models in PyTorch. | Runs the lip sync model's diffusion steps. | Apache-2.0 |
| [DeepCache](https://github.com/horseee/DeepCache) | Speeds up diffusion models by reusing features between steps, no training needed. | Cuts lip sync render time. | Apache-2.0 |
| [Accelerate](https://github.com/huggingface/accelerate) | Runs PyTorch models on whatever hardware you have. | Fits the larger models onto one consumer GPU. | Apache-2.0 |
| [huggingface_hub](https://github.com/huggingface/huggingface_hub) | Python client and CLI for the Hugging Face Hub. | Downloads model weights once and caches them. | Apache-2.0 |
| [PyTorch](https://github.com/pytorch/pytorch) | The deep learning framework most open models run on. | Under every local voice and video model. | BSD-3-Clause |
| [MediaPipe](https://github.com/google-ai-edge/mediapipe) | Google's on-device vision pipelines: faces, hands, poses. | Finds the face before lip sync. | Apache-2.0 |
| [OpenCV (opencv-python)](https://github.com/opencv/opencv-python) | Prebuilt Python packages for the OpenCV computer vision library. | Reads video frames for sync checks. | MIT (OpenCV itself is Apache-2.0) |
| [Pillow](https://github.com/python-pillow/Pillow) | The Python imaging library. | Thumbnails, lower thirds, merch art and image cleanup. | MIT-CMU |
| [sharp](https://github.com/lovell/sharp) | Fast image resizing and conversion for Node.js. | Shrinks game art to WebP for web builds. | Apache-2.0 |
| [NumPy](https://github.com/numpy/numpy) | Arrays and math for Python. | Audio crossfades, pixel math and everything in between. | BSD-3-Clause |
| [SciPy](https://github.com/scipy/scipy) | Scientific computing on top of NumPy. | Procedural brand textures. | BSD-3-Clause |

## Automation and publishing

Browsers, APIs, uploads, feeds and printable files.

| Tool | What it does | How I used it | Licence |
| --- | --- | --- | --- |
| [Playwright](https://github.com/microsoft/playwright) | Drives Chromium, Firefox and WebKit from code. Has a Python port too. | End to end tests for desktop apps and page renders for video frames. | Apache-2.0 |
| [Google API Python Client](https://github.com/googleapis/google-api-python-client) | Official Python client for Google APIs. | YouTube uploads and Blogger posts. | Apache-2.0 |
| [butler](https://github.com/itchio/butler) | The itch.io command line uploader. | Pushes games and Vibehenge albums to itch.io. | MIT |
| [Requests](https://github.com/psf/requests) | HTTP for Python, the simple way. | Every small API call in the pipelines. | Apache-2.0 |
| [feedparser](https://github.com/kurtmckee/feedparser) | Parses RSS and Atom feeds. | Reads news feeds for daily summaries. | BSD-2-Clause |
| [Trafilatura](https://github.com/adbar/trafilatura) | Pulls the main text and metadata out of web pages. | Turns a news link into clean article text. | Apache-2.0 |
| [PyMuPDF](https://github.com/pymupdf/PyMuPDF) | Reads, renders and edits PDFs from Python. | Renders PDF pages to images for proofing. | AGPL-3.0 |
| [Segno](https://github.com/heuer/segno) | QR code generator in pure Python. | QR codes on printable trivia sheets. | BSD-3-Clause |
| [Paramiko](https://github.com/paramiko/paramiko) | SSH and SFTP for Python. | SFTP uploads to Adobe Stock. | LGPL-2.1 |
| [psutil](https://github.com/giampaolo/psutil) | Process and system monitoring for Python. | Watchdog that restarts a radio stream if it stalls. | BSD-3-Clause |
| [discord.js](https://github.com/discordjs/discord.js) | The Node.js library for the Discord API. | The Halfpipe Collective community bot. | Apache-2.0 |
| [node-cron](https://github.com/node-cron/node-cron) | Cron style job scheduling inside Node.js. | Scheduled posts in the community bot. | ISC |
| [pdf-lib](https://github.com/Hopding/pdf-lib) | Create and edit PDFs in any JavaScript environment. | Powers the merge, split and page remover tools on this site. | MIT |
| [JSZip](https://github.com/Stuk/jszip) | Create and read ZIP files in JavaScript. | Batch downloads in this site's free tools and the desktop apps. | MIT or GPL-3.0 |
| [jsPDF](https://github.com/parallax/jsPDF) | Generates PDFs in the browser. | Printable exports in the Wilder Workspace apps. | MIT |
| [PptxGenJS](https://github.com/gitbrent/PptxGenJS) | Builds PowerPoint files in JavaScript. | Slide exports in EasyLessons. | MIT |
| [docx](https://github.com/dolanmiu/docx) | Builds Word documents in JavaScript. | Word exports in EasyLessons. | MIT |
| [fflate](https://github.com/101arrowz/fflate) | Very fast compression in pure JavaScript. | Packs app data for export and import. | MIT |

## Game and app dev

Engines, bundlers, desktop shells and web frameworks.

| Tool | What it does | How I used it | Licence |
| --- | --- | --- | --- |
| [Three.js](https://github.com/mrdoob/three.js) | The JavaScript 3D library. | Stillreach, Mercy Pass and Driving Range. | MIT |
| [glTF Transform](https://github.com/donmccurdy/glTF-Transform) | Reads, edits and optimizes glTF 3D models. | Compresses 3D models before they ship. | MIT |
| [Electron](https://github.com/electron/electron) | Desktop apps with JavaScript, HTML and CSS. | Desktop Halfpipe, Taskbard and the Wilder Workspace apps. | MIT |
| [electron-builder](https://github.com/electron-userland/electron-builder) | Packages Electron apps into installers. | Builds the Windows installers. | MIT |
| [steamworks.js](https://github.com/ceifa/steamworks.js) | Steamworks SDK bindings for Electron and NW.js. | Steam stats, rich presence and cloud saves in Desktop Halfpipe. | MIT |
| [uiohook-napi](https://github.com/SnosMe/uiohook-napi) | Global keyboard and mouse hooks for Node.js. | Turns typing into progress in Taskbard. It counts key presses and never records which keys. | MIT |
| [pngjs](https://github.com/pngjs/pngjs) | PNG encoder and decoder in pure JavaScript. | Sprite and icon processing in game build scripts. | MIT |
| [Vite](https://github.com/vitejs/vite) | Fast dev server and build tool for the web. | Dev server and bundler for most games and apps. | MIT |
| [esbuild](https://github.com/evanw/esbuild) | An extremely fast JavaScript bundler. | Bundles the Desktop Halfpipe web build. | MIT |
| [Wrangler](https://github.com/cloudflare/workers-sdk) | CLI for Cloudflare Workers and Pages. | Deploys game web builds and small game APIs on the free tier. | Apache-2.0 |
| [Supabase JS](https://github.com/supabase/supabase-js) | JavaScript client for Supabase (Postgres, auth, storage). | Sign in and online data for Stillreach and the desktop apps. | MIT |
| [React](https://github.com/react/react) | The library for web and native user interfaces. | The desktop apps and game websites. | MIT |
| [Next.js](https://github.com/vercel/next.js) | The React framework. | Game and studio websites. | MIT |
| [TypeScript](https://github.com/microsoft/TypeScript) | JavaScript with types. | Most app and bot code. | Apache-2.0 |
| [Tailwind CSS](https://github.com/tailwindlabs/tailwindcss) | Utility first CSS framework. | Styling for the apps and game sites. | MIT |
| [Zustand](https://github.com/pmndrs/zustand) | Small state management for React. | App state in the desktop apps. | MIT |
| [Zod](https://github.com/colinhacks/zod) | TypeScript first schema validation. | Validates config and saved data. | MIT |
| [Motion](https://github.com/motiondivision/motion) | Animation library for React and JavaScript (formerly Framer Motion). | UI transitions in the desktop apps. | MIT |
| [Recharts](https://github.com/recharts/recharts) | Charts built with React and D3. | Price charts in Ball Street. | MIT |
| [Vitest](https://github.com/vitest-dev/vitest) | Test runner powered by Vite. | Tests for the community bot. | MIT |
| [Oxc (oxlint)](https://github.com/oxc-project/oxc) | A very fast JavaScript linter and toolchain in Rust. | Linting before builds. | MIT |

## Contributing

This is a personal list of what I actually use, so I am not taking additions. If a link or licence is wrong, open an issue.

## Licence

The list itself is released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Each linked project keeps its own licence.
