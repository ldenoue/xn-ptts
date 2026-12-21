# xn-ptts

## 🚀 [Try the live browser demo →](https://ldenoue.github.io/xn-ptts/)

No installation or server required. Pick an engine, choose a voice and language,
load the weights, and generate speech entirely in your browser.

`xn-ptts` is a Rust implementation of
[Kyutai Pocket TTS](https://github.com/kyutai-labs/pocket-tts) built on
[`xn`](https://github.com/LaurentMazare/xn). The web demo also makes it easy to
compare Pocket TTS backends with Phonon models from 4.5m to 40m, PiVo 1.4M, tiny-voca 4.5M,
Underdog Woof, Kale TTS nano 7.5M, Supertonic 3, and Kokoro 82M.

## Why try the demo?

- Runs client-side with WebAssembly: text and generated audio stay in the browser.
- Streams Pocket TTS audio as it is generated.
- Offers multiple engines and quantization choices in one page.
- Caches downloaded models and voices for faster subsequent sessions.
- Lets you replay and save the generated WAV audio.
- Includes multilingual Pocket TTS through the Candle Q8_0 engine.

## Engines

| Picker option | Languages | Approximate first download | Notes |
| --- | --- | ---: | --- |
| **xn GGUF q8/f32** | English | 192 MB (q8) or 286 MB (f32), including voices | This repository's native `xn` Pocket TTS implementation |
| **Phonon 31m q8/f32** | English | ~65 MB (q8) or ~103 MB (f32) | Streaming [`phonon-tts`](https://github.com/gradium-ai/xn-ptts/blob/main/ptts-wasm/js/README.md#streaming) browser package |
| **Phonon 4.5m q8** | English | ~11.5 MB | Nine voices embedded in the checkpoint; CC BY-NC 4.0 |
| **Phonon 6.8m q8** | English | ~14.6 MB | Default and catalog voices; CC BY-NC 4.0 |
| **Phonon 13.3m q8** | English | ~22.1 MB | Default and catalog voices; CC BY-NC 4.0 |
| **Phonon 40m q8** | English, French, German, Spanish, Portuguese | ~75 MB per language | Separate streaming checkpoint per language; CC BY-NC 4.0 |
| **Phonon 40m multilingual q8** | English, French, German, Spanish, Portuguese | ~75 MB | One multilingual Phonon checkpoint; CC BY-NC 4.0 |
| **[PiVo 1.4M ORT](https://github.com/ldenoue/PiVo-1.4M-web)** | English | ~9.4 MB | Two voices and adjustable speed; complete 16 kHz WAV output |
| **[tiny-voca 4.5M ORT](https://github.com/n4ze3m/tiny-voca)** | English | ~27 MB | Two voices, adjustable speed, sentence-by-sentence 24 kHz playback; Apache-2.0 |
| **[Underdog Woof WebGPU](https://underdog.ai/woof)** | English | ~31.7 MB | One Isla voice; streaming 24 kHz audio; WebGPU and non-commercial use only |
| **[Kale TTS nano 7.5M ORT](https://huggingface.co/KaleComputer/kale-tts-1-nano)** | English (US and UK voices) | ~20 MB | Nano INT8 graph only; ten synthetic voices; 24 kHz output; Apache-2.0 |
| **Candle Q8_0 multilingual** | English, French, German, Spanish, Portuguese, Italian | ~142 MB per language, including the selected voice | Based on [`idle-intelligence/tts-web`](https://github.com/idle-intelligence/tts-web); 26 voices available on demand |
| **Supertonic 3 ORT** | Arabic, English, French, German, Portuguese, Italian, Spanish | ~401 MB | Multilingual ONNX Runtime Web engine |
| **Kokoro 82M ORT** | English (US and UK voices) | ~93 MB | `kokoro-js` with q8, q4f16, and q4 choices |

For the multilingual Candle engine, changing the language automatically selects
a suitable default voice and inserts example text in that language. Each
language has its own model; switching languages may therefore trigger another
download. Assets are retained in the browser Cache API until **Clear Cache** is
used.

Except for Phonon 4.5m, the Phonon engines include each checkpoint's default
voice plus a curated set of language-compatible voices from the public
[`gradium/phonon-voices`](https://huggingface.co/gradium/phonon-voices)
catalog. Catalog voices are downloaded on demand and work with every Phonon
checkpoint that accepts external voices. Phonon 4.5m instead provides nine
voices embedded directly in its weights.

PiVo uses the browser implementation from
[`ldenoue/PiVo-1.4M-web`](https://github.com/ldenoue/PiVo-1.4M-web). Its model
and CMU dictionary are loaded from a pinned revision of the official
[`empero-ai/PiVo-1.4M`](https://huggingface.co/empero-ai/PiVo-1.4M) repository;
upstream license notices are preserved under `ptts-wasm/www/pivo-model/`.

tiny-voca uses the official Pyodide and ONNX Runtime Web inference path. Its
model and pronunciation dictionary are loaded from a pinned revision of
[`n4ze3m/tiny-voca`](https://huggingface.co/n4ze3m/tiny-voca), rather than
GitHub Pages. Only the 67 KB Dizione source archive used by the upstream demo
is bundled locally; provenance and Apache-2.0 licenses are preserved under
`ptts-wasm/www/tiny-voca-runtime/`.

Woof uses Underdog's one-voice WebGPU runtime. Its unchanged model files are
served from the attributed
[`ldenoue/Underdog-Woof-WebGPU`](https://huggingface.co/ldenoue/Underdog-Woof-WebGPU)
mirror rather than GitHub Pages. Woof requires visible attribution and is
restricted to non-commercial use unless separately licensed; its license and
NOTICE are preserved under `ptts-wasm/www/woof-runtime/`.

Kale uses the official `kale-tts` browser API and the 7.5M-parameter nano
INT8 ONNX graph. The model, pronunciation front end, and selected synthetic
voice are fetched from the official Kale Space and retained in the browser's
Cache API. The 45.7M-parameter tiny model and nano FP32 graph are not loaded.

The gated 4.5m, 6.8m, 13.3m, and 40m checkpoints are served to the browser
from attributed, q8-only public mirrors under
[`ldenoue`](https://huggingface.co/ldenoue). Their pinned commits preserve the
original Gradium model cards and CC BY-NC 4.0 license.

## Run the web demo locally

Prebuilt WebAssembly files are checked in, so the quickest option is:

```bash
cd ptts-wasm/www
python3 -m http.server 8080
```

Then open [http://localhost:8080](http://localhost:8080).

To rebuild this repository's `xn` WebAssembly engine first:

```bash
cargo install wasm-pack
cd ptts-wasm
make build
cd pkg
python3 -m http.server 8080
```

More WebAssembly build and browser compatibility details are in
[`ptts-wasm/README.md`](ptts-wasm/README.md).

## Native command-line example

The Rust example downloads the required Pocket TTS assets from Hugging Face on
first use:

```bash
cargo run --release -p ptts --features sp --example pocket_tts -- \
  "Hello from Pocket TTS running with xn." \
  --voice alba \
  --quant q8 \
  --output output.wav
```

Run it with `--help` to see the available sampling, voice, weight, and device
options.

## Workspace layout

- `ptts/` — Pocket TTS model implementation and native examples.
- `ptts-wasm/` — browser bindings, demo UI, workers, and checked-in WASM builds.
- `ptts-ws-server/` — streaming WebSocket TTS server.
- `ptts-pyo3/` — Python bindings built with Maturin.
- `vendor/xn/` — the tensor and inference runtime used by the native engine.

## Credits and licenses

This project builds on
[Kyutai Pocket TTS](https://github.com/kyutai-labs/pocket-tts),
[`xn`](https://github.com/LaurentMazare/xn),
[`phonon-tts`](https://github.com/gradium-ai/xn-ptts#browser),
[`PiVo`](https://huggingface.co/empero-ai/PiVo-1.4M) by Empero Research,
[`tiny-voca`](https://github.com/n4ze3m/tiny-voca) by Muhammed Nazeem,
[`Underdog Woof`](https://underdog.ai/woof),
[`Kale TTS`](https://huggingface.co/KaleComputer/kale-tts-1-nano), and
[`idle-intelligence/tts-web`](https://github.com/idle-intelligence/tts-web).
The repository's original code is available under MIT or Apache 2.0; bundled
third-party components remain under their own licenses. The bundled Idle
Intelligence WASM license is preserved in
[`ptts-wasm/IDLE_TTS_WEB_LICENSE`](ptts-wasm/IDLE_TTS_WEB_LICENSE).
