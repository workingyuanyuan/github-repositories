---
title: local-tts-sfx
description: Local GPU service that gives coding agents narration speech and sound effects through MCP, CLI or HTTP.
repo: workingyuanyuan/local-tts-sfx
appliesTo: Commit e8f7e11 on branch main. Linux x86_64, native or WSL2, with an NVIDIA GPU. The repository has no tagged release.
caveat: The default speech model, Fish Audio Drama 3, is not Apache-2.0. Under the Fish Audio Community License v1.0, commercial use is free only while the annual revenue of the user and its affiliates is below USD 500,000, and no hosted service is licensed. The service binds to 127.0.0.1 without authentication, so do not expose the port.
effectiveDate: 2026-12-14
lastVerified: 2026-12-20
sources:
  - title: README.md at commit e8f7e11
    url: https://github.com/workingyuanyuan/local-tts-sfx/blob/e8f7e11dc81114881609806a509684e43ba8631b/README.md
  - title: LICENSE at commit e8f7e11
    url: https://github.com/workingyuanyuan/local-tts-sfx/blob/e8f7e11dc81114881609806a509684e43ba8631b/LICENSE
  - title: NOTICE at commit e8f7e11
    url: https://github.com/workingyuanyuan/local-tts-sfx/blob/e8f7e11dc81114881609806a509684e43ba8631b/NOTICE
---

## Facts

| Field | Value |
| --- | --- |
| Kind | Local text-to-speech and sound-effect service for coding agents such as Claude Code and Codex |
| License | Apache-2.0 for the project. The weights of the default speech model are under the Fish Audio Community License v1.0 and are not part of the repository |
| Speech models | Fish Audio Drama 3 (`fish-drama3`), the default since 2026-11-28, run by audio.cpp. MOSS-TTS-Local-Transformer-v1.5 (`moss-tts-local-v1.5`) |
| Sound-effect model | MOSS-SoundEffect v2.0, optional, at most 30 seconds per clip |
| Interfaces | MCP stdio server `tts-mcp`, command line `tts`, HTTP API partly compatible with OpenAI `/v1/audio/speech` |
| Default address | `127.0.0.1:8765` |
| Output formats | wav, flac, mp3. Drama 3 writes 44.1 kHz mono, MOSS-TTS 48 kHz stereo |
| Python | 3.12, environment built by `uv` from `uv.lock` |
| Repository name | The repository is `local-tts-sfx`. The README clones `workingyuanyuan/local-tts.git`; GitHub resolves that name to this repository |
| Releases | None |

## Requirements

| Item | Requirement |
| --- | --- |
| Operating system | Linux x86_64, native or WSL2. A systemd user service is recommended; without systemd the server runs in the foreground |
| GPU | NVIDIA GPU with bf16 support, Ampere or RTX 30 series or newer. 16 GB of VRAM or more is recommended. A 16 GB card was not tested |
| Driver | NVIDIA driver that supports CUDA 12.8, Linux 570 or newer. No separate CUDA Toolkit or nvcc is needed |
| Disk | About 16.5 GiB of MOSS-TTS weights in `~/.cache/huggingface/`, and about 7.3 GiB for `.venv` |
| Tools | `git`, `ffmpeg`, `uv` |
| Drama 3, the default speech model | About 22.9 GiB (24.6 GB) of weights and about 1.9 GiB for `workers/fish-drama3/`. With all 40 MoE expert layers on the CPU, the default, it needs about 18 GiB of RAM or more |
| Sound effects, optional | About 11 GiB more weights and about 7.5 GiB for `workers/moss-sfx/.venv` |

Tested in full only on an RTX 5090 Laptop with 24 GB under WSL2.

## Drama 3 licence

The Drama 3 weights (`Jmica/Drama-3-GGUF`, an independent GGUF conversion of `fishaudio/drama-3`) are under the Fish Audio Community License v1.0, copyright 39 AI, INC. Neither the weights nor audio.cpp are distributed with the repository; `scripts/install_fish_drama3.sh` downloads them.

- Research and non-commercial use is free.
- Commercial use is free only while the annual revenue of the user and its affiliates combined is below USD 500,000. Once revenue reaches it, Fish Audio must be notified within 30 days, and after a 90-day transition a separate commercial licence is needed.
- No hosted service is licensed: the model may not be opened to third parties so that they generate speech from their own text or voice samples, through an API, a website or the like. Narration for one's own content, and finished audio files made for a client, do not count as a hosted service.
- The voice of an identifiable real person may not be imitated without that person's consent, and the output may not be used to train other speech models.
- A product that distributes or offers the model must display "Built with Fish Audio" prominently.
- audio.cpp v0.9.6 is Apache-2.0, copyright ShugoAI LLC. Its CUDA 12 libraries come from NVIDIA's `nvidia-*-cu12` Python wheels under NVIDIA's licence.
- MOSS-TTS, the MOSS-SoundEffect code and the demo voice recordings are Apache-2.0. The MOSS-SoundEffect v2.0 model card states Apache-2.0.

## Install

Run every command from the project root.

```bash
git clone --recurse-submodules https://github.com/workingyuanyuan/local-tts.git
cd local-tts
UV_HTTP_TIMEOUT=600 uv sync --frozen
uvx --from huggingface_hub hf download OpenMOSS-Team/MOSS-TTS-Local-Transformer-v1.5 --revision be7766a6735b98bd793f7c79fb720b4d0f5d13b8
uvx --from huggingface_hub hf download OpenMOSS-Team/MOSS-Audio-Tokenizer-v2 --revision f6e20e543b33d2c252a7ef71bdf8aa71e5ff9169
scripts/install_fish_drama3.sh --download-weights
scripts/install_service.sh
mkdir -p ~/.local/bin && ln -sfn "$PWD/.venv/bin/tts" ~/.local/bin/tts
claude mcp add -s user local-tts -- "$PWD/.venv/bin/tts-mcp"
codex mcp add local-tts -- "$PWD/.venv/bin/tts-mcp"
scripts/install_agent_rules.sh
.venv/bin/tts health
```

| Step | What it does |
| --- | --- |
| `uv sync --frozen` | Builds `.venv` from `uv.lock` |
| `hf download` twice | Downloads the pinned MOSS-TTS model and codec weights |
| `scripts/install_fish_drama3.sh --download-weights` | Installs the CUDA 12 libraries in `workers/fish-drama3` and the pinned audio.cpp server, and downloads the Drama 3 weights, about 25 GB. The server and the weights are checked against sha256 |
| `scripts/install_service.sh` | Installs and starts the systemd user service |
| `ln -sfn` | Optional. Makes `tts` runnable from `~/.local/bin`, which must be in `PATH` |
| `claude mcp add`, `codex mcp add` | Registers the MCP server. Skip the agent you do not use |
| `scripts/install_agent_rules.sh` | Installs the `narration` and `sound-effects` skills for Claude Code and Codex |
| `tts health` | Confirms the service is running |

The project path must not contain spaces, `%`, quotes or backslashes.

Without `--download-weights`, `scripts/install_fish_drama3.sh` only checks the weights and prints the download command. Without the Drama 3 runtime, a speech request for `fish-drama3`, or one that names no model, returns 503 `model_not_installed`; without the weights it returns 503 `model_weights_missing` when the model loads. Other models still work. To run without Drama 3, for example with too little RAM or where its licence does not fit, set `default` in `config/models.yaml` to `moss-tts-local-v1.5` and restart the service.

## Install sound effects

The sound-effect model has its own environment because its package versions conflict with the service.

```bash
UV_HTTP_TIMEOUT=600 uv sync --frozen --project workers/moss-sfx
uvx --from huggingface_hub hf download OpenMOSS-Team/MOSS-SoundEffect-v2.0 --revision e35df4d82fbe87fcd5d14e5d100e349c0c3c076d
systemctl --user restart local-tts
```

Without the worker environment, sound-effect requests return 503 `sfx_worker_not_installed`, and speech still works.

## Run and stop

```bash
systemctl --user restart local-tts
systemctl --user stop local-tts
systemctl --user status local-tts
journalctl --user -u local-tts -f
curl -s localhost:8765/health
```

Without systemd, run the server in the foreground:

```bash
HF_HUB_OFFLINE=1 .venv/bin/tts-server
```

- The model loads on the first request, in about 10 to 20 seconds, and unloads after 10 minutes idle.
- Only one model is loaded at a time. Switching takes tens of seconds, so generate all speech and all sound effects of a task in separate batches, and do not alternate between the two speech models.
- The port can be changed in `config/server.yaml` or with `LOCAL_TTS_PORT`. Clients use `LOCAL_TTS_URL`.

## Speech models

MOSS-TTS is used only when a request names it: `model: "moss-tts-local-v1.5"`, or `-m moss-tts-local-v1.5` in the CLI, with `language` and `voice`. Drama 3 became the default because MOSS-TTS, without a voice, often rendered the first segment unintelligibly: in long Chinese text without a voice it did so with all 6 seeds tried, and Drama 3 read them correctly.

| | MOSS-TTS | Drama 3 (default) |
| --- | --- | --- |
| Output | 48 kHz stereo | 44.1 kHz mono. Files of the two models cannot be joined with `-c copy` |
| `language` | Accepted, and recommended | Rejected with `unsupported_parameter`; the model detects the language. `seed` is its only option |
| `[pause 1.5s]` marks | The model pauses by itself | The service splits the text at the mark and inserts silence of the exact length |
| Pinyin to correct a reading | Supported | Not supported |
| Control tokens such as `<\|speaker:0\|>` | None | Rejected with `unsupported_markup`. Bracket tags such as `[laughs]` reach the model as written |
| Voice cloning | Reference recording | Reference recording and its exact transcript. A voice without a transcript cannot be used |
| Batch generation | `batch_size` or `LOCAL_TTS_BATCH_SIZE` | Not supported |

- `cpu_expert_layers` in `config/models.yaml` (default 40, range 0 to 40, or `LOCAL_TTS_DRAMA3_CPU_EXPERT_LAYERS`) is the number of MoE expert layers computed on the CPU. Fewer layers run faster but need more VRAM. On the 24 GB laptop GPU, 40 layers peaked at about 10.5 to 12 GB with an RTF of about 0.63 to 0.69, 24 layers at about 19 GB with 0.51, and 12 layers at 23.7 GB with 0.43, too close to the limit. In a later run with 30-second segments and `cuda_perf`, 8 layers peaked at 24.1 GB and once crashed the service for lack of VRAM. The peak is about 3 GB above the use after loading, so leave 2 GB or more for other programs. Too little VRAM returns `gpu_out_of_memory`.
- `perf_mode` is `"off"` by default, or `"cuda_perf"` (`LOCAL_TTS_DRAMA3_PERF_MODE`): faster with most expert layers on the GPU, and a given `seed` then gives different audio. In YAML, `off` must be quoted.
- Loading starts an audio.cpp server as a child process on a random port of 127.0.0.1, in about 5 to 15 seconds when the weights are in the system cache. On GPUs of sm_90 or newer, the first segment after the first load takes about 40 seconds more to compile CUDA kernels; the result is kept in `cuda-jit/` under `LOCAL_TTS_CACHE_DIR`.

## CLI

```bash
tts say "你好，歡迎收看。" -o /abs/path/hello.wav
tts say -f script.txt -v demo_zh_female -o /abs/out.mp3
tts say "您来自哪 zuo4 cheng2 shi4？" -m moss-tts-local-v1.5 -l zh -v demo_zh_female -o /abs/moss.wav
tts say "..." -o /abs/out.wav --no-wait --json
tts job <job_id> --wait -o /abs/out.wav
tts clips deck.json -d /abs/audio -v demo_zh_female
tts add-voice NAME /abs/ref.wav --description "..." -l zh -t "錄音裡說的話"
tts sfx "a heavy wooden door slams shut" -s 3 -o /abs/door.wav
tts sfx-clips effects.json -d /abs/sfx
tts cancel <job_id>
tts jobs
tts unload
tts models
tts voices
tts health
```

- `-o` must be an absolute path. The file extension selects the format.
- An existing target is an error unless `--overwrite` is given.
- The first line says "Hello, welcome to the show" in Chinese; the default model, Drama 3, detects the language itself and rejects `-l`. MOSS-TTS needs `-m moss-tts-local-v1.5` and `-l`. The third line asks "which city are you from?" in Chinese and spells the last three characters in pinyin with tone numbers to fix their reading, which only MOSS-TTS supports.
- `tts clips FILE` takes a JSON array such as `[{"id": "s01", "text": "..."}]` and writes one file per clip.
- `tts add-voice` registers a voice. `-t` takes the exact transcript of the recording; in the example its placeholder reads "the words spoken in the recording". Drama 3 needs it. Without `-m` and without a transcript, the voice is registered without Drama 3 and the result names the skipped model and the reason; naming Drama 3 with `-m` and giving no transcript returns 400 `transcript_required`.
- `tts unload` frees VRAM only when no job is running or queued; otherwise it returns `model_busy`.
- `tts sfx` requires `-s`, the length in seconds, at most 30.

| Exit code | Meaning |
| --- | --- |
| 0 | Done |
| 1 | Error |
| 2 | Usage error |
| 3 | Still processing, after `--no-wait` or a timeout. The job keeps running |
| 4 | A multi-clip job ended with some clips failed or not written |

## MCP tools

| Tool | Purpose |
| --- | --- |
| `generate_speech` | One audio file from `text` to an absolute `output_path` |
| `get_speech_job` | Waits for a pending speech job and writes the file |
| `generate_speech_clips` | Up to 100 clips, one file each, in `output_dir` |
| `get_speech_clips` | Waits for a multi-clip speech job |
| `generate_sound_effect` | One sound effect from `prompt` and `seconds` |
| `get_sound_effect_job` | Waits for a sound-effect job |
| `generate_sound_effect_clips` | Up to 100 sound effects, one file each |
| `get_sound_effect_clips` | Waits for a multi-clip sound-effect job |
| `cancel_speech_job` | Cancels a speech or sound-effect job |
| `list_speech_jobs` | Lists jobs the service still remembers, to recover a lost `job_id` |
| `unload_model` | Unloads the current model to free VRAM when no job is running or queued; otherwise returns `model_busy` |
| `register_voice` | Registers a voice from a 3 to 30 second reference recording; `transcript`, at most 1,000 characters, is required for Drama 3 |
| `list_models`, `list_voices`, `tts_status` | Read-only queries |

A call waits 45 seconds by default. A long narration returns `status: "pending"` with a `job_id` and a `next` field; call the tool named in `next` with those arguments instead of sending the text again. Every tool rejects a parameter the model does not take with `unsupported_parameter`, such as `language` for Drama 3.

## Known limits

- MOSS-TTS sometimes misreads a word or drops the first few words of a clip. A dropped sentence usually triggers a retry, but a few missing words inside a sentence are not detected. When completeness matters, compare with speech recognition using `scripts/asr_compare.py` and listen.
- When the target text is close in topic to the reference recording of a voice, the model may speak words from the reference recording. Choose a reference recording on an unrelated topic.
- Without a `voice`, the voice stays the same inside one call and differs between calls. Fix a `voice`, or generate all clips in one multi-clip job.
- The audio.cpp server of Drama 3 also listens on 127.0.0.1, on a random port without authentication, so other programs on the same machine can reach it.
- Drama 3 was tested only on the 24 GB laptop GPU. It supports no `<|speaker:N|>` multi-speaker tokens, no streaming and no `language`, and Chinese characters with several readings cannot be corrected with pinyin.
- Background music and songs are outside the sound-effect model's scope.
