# Automated Documentary Video Pipeline

> Local AI pipeline that turns any book into a 15-minute documentary video.
> Runs entirely on a single consumer GPU. No cloud APIs.

A personal R&D project to explore what's possible with the current generation of open-source AI models when you orchestrate them properly. Given a PDF book, the system produces a finished documentary video — narration, visuals, subtitles, and final cut — without human intervention beyond providing the source material.

**Status**: Working prototype. First documentary generated end-to-end on Santiago Posteguillo's *Roma Soy Yo* (Julio Cesar). 15 minutes, 50 scenes, fully automated.

> This repository is a **public showcase** for portfolio purposes. The implementation source code is kept private.

---

## What it does

Input: a PDF book + a one-paragraph creative brief.

Output: an MP4 documentary video with original narration in Spanish, AI-generated cinematic imagery, and burned-in subtitles.

```
Book (PDF) ──┐
             ├──► [Pipeline] ──► Documentary video (MP4, 16:9, 15 min, with subtitles)
Brief ───────┘
```

The pipeline runs five AI models sequentially on a single 12 GB GPU, swapping them in and out of VRAM between stages.

---

## Architecture

Strictly sequential execution — only one model in VRAM at a time. A JSON document threads state between stages.

```
┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│  Stage 1     │   │  Stage 2     │   │  Stage 3     │   │  Stage 4     │   │  Stage 5     │
│  Script      │──►│  Voice       │──►│  Images      │──►│  Subtitles   │──►│  Assembly    │
│  generation  │   │  synthesis   │   │  generation  │   │  generation  │   │              │
└──────────────┘   └──────────────┘   └──────────────┘   └──────────────┘   └──────────────┘
       │                  │                  │                  │                  │
   Qwen 3.5 9B        edge-tts         SDXL + post-proc   faster-whisper    MoviePy + FFmpeg
   (~10 GB VRAM)      (CPU only)       (~7 GB VRAM)       (~3 GB VRAM)      (CPU only)
```

Each stage is **resumable per-scene** — if generation fails on scene 37 of 50, restarting the pipeline picks up from scene 37 without re-running the previous 36.

---

## Sample output

A few representative frames from the generated *Roma Soy Yo* documentary (15 minutes, 50 scenes total). All images are 1344×768, generated locally, post-processed with cinematic color grading + film grain to mask the typical "AI look".

| | |
|---|---|
| ![](samples/01_tribunal.png) | ![](samples/02_proscriptions.png) |
| Opening tribunal scene (in medias res) | The proscriptions of Sulla |
| ![](samples/03_battle.png) | ![](samples/04_senate.png) |
| Battle of Aquae Sextiae (102 BC) | Roman senate chamber |
| ![](samples/05_legion.png) | ![](samples/06_caesar.png) |
| Legionaries on the march | Young Caesar |

---

## Tech stack and key decisions

### Why each model

| Layer | Model | Why this one |
|---|---|---|
| LLM | Qwen 3.5 9B (Ollama) | Strong native Spanish, JSON-mode constrained decoding, fits in 10 GB |
| TTS | edge-tts `es-ES-AlvaroNeural` | Best free Castilian voice available; runs on CPU, no GPU contention |
| Images | SDXL fp16 | 13 s/image vs 5+ minutes for FLUX with CPU offloading on 12 GB |
| Subtitles | faster-whisper large-v3 | 4× faster than vanilla Whisper at the same accuracy |
| Assembly | MoviePy v2 + FFmpeg | Programmatic editing; FFmpeg subtitle burn is 10× faster than rendering through Python |

### Three decisions that mattered

**1. Sequential model loading, not parallel.** The naive instinct is to keep models hot in memory. With 12 GB total VRAM and a 12 B parameter image model, that's not an option. The orchestrator unloads each model fully (`del + gc.collect + torch.cuda.empty_cache + torch.cuda.synchronize`) before loading the next. Total runtime is dominated by image generation, not model swapping, so the ergonomic win of keeping things simple beats the marginal speedup of cleverer scheduling.

**2. Chapter-aware chunking for long source material.** Posteguillo's novel is ~194,000 words — 30× larger than the model's effective context window. Naive truncation produces a script that only covers the first chapter. The pipeline samples representative sections distributed across the book and runs the LLM five times, each producing scenes for one section, then merges them. This gives a documentary that follows the book's actual narrative arc instead of stopping at chapter 3.

**3. Post-processing is what kills the "AI look".** The first videos had the telltale plasticky over-saturated AI aesthetic. The fix wasn't a better image model — it was a 50-line Python post-process: warm color grade, desaturate to 80%, add film grain weighted by luminance, vignette, subtle chromatic aberration. Beta testers stopped flagging the images as AI-generated after this was added. Sometimes the right answer isn't the bigger model.

---

## Iterations

This project went through several visible quality jumps. Each one started with showing the output to someone and asking what felt wrong.

| Version | Problem reported | Fix |
|---|---|---|
| v1 | "It sounds Italian" | Replaced XTTS v2 → F5-TTS → edge-tts after F5-TTS still produced Italian-tinted output |
| v2 | "Black bars on the sides" | Switched 1024×1024 square → 1344×768 16:9 |
| v3 | "Only 5 minutes long" | Added `--duration` CLI flag; LLM script generation now adapts to target length via batched calls |
| v4 | "Voice cuts oddly between sentences" | Added text preprocessor (Roman numeral expansion, abbreviation expansion, sentence-aware chunking 15-25 words); FFmpeg loudnorm + soft compressor on every audio chunk |
| v5 | "Caesar looks different in every scene" + "the streets look too clean for ancient Rome" | Added structured prompt blocks with Republican-era detail (lorica hamata, oil lamps, dirty streets), aggressive negative prompts against anachronisms, cinematic post-processing |

Most of these were not "better model" problems. They were "better orchestration" problems.

---

## Performance

End-to-end generation of a 15-minute documentary on an RTX 4070 Super:

| Stage | Time | Notes |
|---|---|---|
| Script (50 scenes, 5 LLM batches) | ~13 min | Bottleneck is LLM throughput on a 9B model |
| Voice synthesis | ~3 min | edge-tts is parallelizable but currently serial |
| Image generation (50 frames @ 1344×768) | ~8 min | SDXL with CPU offload, attention slicing, VAE tiling |
| Subtitle generation | <1 min | faster-whisper int8 |
| Video assembly + subtitle burn | ~12 min | MoviePy render is the slow part; FFmpeg burn is fast |
| **Total** | **~37 min** | For 15 minutes of finished video |

Disk: ~50 MB for the final MP4. Models cached locally consume ~25 GB.

---

## What I learned building this

- **Glue code is the product.** The interesting work isn't the models — it's the orchestration that makes five independent models behave like one coherent system. VRAM budgeting, error recovery, resumability, intermediate state schemas.
- **User feedback finds bugs that benchmarks miss.** Every quality jump came from a person watching the output, not from a metric. The "voice sounds Italian" feedback turned into three days of TTS A/B testing.
- **Local AI is genuinely production-viable in 2026.** A consumer GPU plus open weights can produce work that would have required a cloud bill or a creative team two years ago. The ceiling is rising fast.
- **Prompt engineering beats model size, often.** Switching from a 12 B model to a 2.5 B model costs nothing if your prompts are good. A bigger model with weak prompts loses to a smaller model with strong, specific, period-accurate prompts every time.

---

## Skills demonstrated

- Pipeline architecture: multi-stage workflow with intermediate state, resumability, error recovery
- Resource-constrained ML engineering: VRAM management, quantization, CPU offloading, model swapping
- Local LLM application development: Ollama integration, structured JSON output, multi-call orchestration for long-context tasks
- Image generation: Stable Diffusion XL pipeline configuration, prompt engineering, negative prompting, post-processing
- TTS and audio: voice selection, text preprocessing, loudness normalization, dynamic range compression
- Video processing: MoviePy v2 (current API), FFmpeg subtitle burning, format conversion
- Production engineering: CLI design (`--duration`, `--stage`, `--project`), config-driven behavior, logging, observability

---

## Roadmap

- Character consistency across scenes (the obvious remaining quality gap — Caesar's face shifts noticeably between frames)
- Music bed and sound design
- Multi-language output (English, French) reusing the same script
- Custom character LoRA training pipeline
- Migration to FLUX.2 Klein 4B once GGUF Q5 quantization stabilizes (would close the photorealism gap to commercial tools)

---

## About

Built as a personal exploration of what's possible with local open-source AI in 2026. Originally motivated by wanting to turn a 600-page novel into a watchable summary in an afternoon. Ended up being a year-long exercise in pipeline engineering disguised as a video generator.

Source code is private. Happy to walk through the architecture, technical decisions, or any specific part of the implementation in conversation.

---

*All artifacts in this README are samples from a working build of the system.*
