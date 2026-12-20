---
title: local-tts-sfx
description: 讓 coding agent 用本機 GPU 生成旁白語音與音效的服務，提供 MCP、CLI 與 HTTP。
repo: workingyuanyuan/local-tts-sfx
appliesTo: main 分支的 commit e8f7e11。環境為搭載 NVIDIA GPU 的原生 Linux x86_64 或 WSL2。這個專案沒有任何已標記的發行版。
caveat: 預設語音模型 Fish Audio Drama 3 不是 Apache-2.0。依 Fish Audio Community License v1.0，商業用途只在使用者與關係企業合計年營收低於 50 萬美元時免費，且不授權託管服務（Hosted Service）。服務僅綁定在 127.0.0.1 且沒有身分驗證，請勿對外開放這個連接埠。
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

## 事實

| 欄位 | 內容 |
| --- | --- |
| 類型 | 供 Claude Code、Codex 等程式設計 agent 使用的本機文字轉語音與音效服務 |
| 授權 | 專案本身為 Apache-2.0。預設語音模型的權重採 Fish Audio Community License v1.0，不包含在專案中 |
| 語音模型 | Fish Audio Drama 3（`fish-drama3`），自 2026-11-28 起為預設，由 audio.cpp 執行。MOSS-TTS-Local-Transformer-v1.5（`moss-tts-local-v1.5`） |
| 音效模型 | MOSS-SoundEffect v2.0（選裝），每段最長 30 秒 |
| 介面 | MCP stdio 伺服器 `tts-mcp`、命令列 `tts`、部分相容於 OpenAI `/v1/audio/speech` 的 HTTP API |
| 預設位址 | `127.0.0.1:8765` |
| 輸出格式 | wav、flac、mp3。Drama 3 輸出 44.1 kHz 單聲道，MOSS-TTS 輸出 48 kHz 立體聲 |
| Python | 3.12，由 `uv` 依 `uv.lock` 建立環境 |
| 專案名稱 | 專案名稱為 `local-tts-sfx`。README clone 的是 `workingyuanyuan/local-tts.git`，GitHub 會將該名稱導向此專案 |
| 發行版 | 無 |

## 需求

| 項目 | 需求 |
| --- | --- |
| 作業系統 | 原生 Linux x86_64 或 WSL2。建議搭配 systemd 使用者服務；若無 systemd 則於前景執行伺服器 |
| GPU | 支援 bf16 的 NVIDIA GPU，Ampere 或 RTX 30 系列以上。建議 16 GB 以上 VRAM。未曾在 16 GB 顯示卡上實測 |
| 驅動程式 | 支援 CUDA 12.8 的 NVIDIA 驅動程式，Linux 570 以上。不需另外安裝 CUDA Toolkit 或 nvcc |
| 磁碟空間 | `~/.cache/huggingface/` 中約 16.5 GiB 的 MOSS-TTS 權重，以及 `.venv` 約 7.3 GiB |
| 工具 | `git`、`ffmpeg`、`uv` |
| Drama 3（預設語音模型） | 權重約 22.9 GiB（24.6 GB），`workers/fish-drama3/` 約 1.9 GiB。預設把 40 層 MoE 專家全放在 CPU，此時需要約 18 GiB 以上的記憶體（RAM） |
| 音效（選裝） | 額外約 11 GiB 權重，以及 `workers/moss-sfx/.venv` 約 7.5 GiB |

完整測試僅在 WSL2 下的 RTX 5090 Laptop（24 GB）執行過。

## Drama 3 授權

專案使用的 Drama 3 權重是第三方把 `fishaudio/drama-3` 轉成 GGUF 的 `Jmica/Drama-3-GGUF`，授權為 Fish Audio Community License v1.0，著作權人是 39 AI, INC.。專案本身不附這份權重，也不附 audio.cpp；兩者都在執行 `scripts/install_fish_drama3.sh` 時才下載。

- 拿來做研究或非商業用途，不必付費。
- 商業用途的免費門檻是年營收：使用者連同關係企業合計未滿 50 萬美元才適用。營收一旦到達門檻，30 天內要通知 Fish Audio；再經過 90 天的過渡期，就必須和 Fish Audio 另簽商業授權。
- 授權不涵蓋託管服務，也就是讓第三方透過 API、網站等管道，拿他們自己的文字或聲音樣本來生成語音。為自己的內容配旁白，或替客戶做好音檔再交付，不屬於託管服務。
- 模仿某位可辨識真人的聲音，必須先取得當事人同意；生成的音訊不得用來訓練別的語音模型。
- 對外散布或提供用到這個模型的產品，要在顯眼處標示 "Built with Fish Audio"。
- audio.cpp v0.9.6 為 Apache-2.0，版權屬於 ShugoAI LLC。它的 CUDA 12 函式庫來自 NVIDIA 的 `nvidia-*-cu12` Python wheels，採 NVIDIA 授權。
- MOSS-TTS、MOSS-SoundEffect 的程式與 demo 參考音檔為 Apache-2.0。MOSS-SoundEffect v2.0 的模型頁面標示 Apache-2.0。

## 安裝

所有指令皆於專案根目錄執行。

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

| 步驟 | 作用 |
| --- | --- |
| `uv sync --frozen` | 依 `uv.lock` 建立 `.venv` |
| 兩次 `hf download` | 下載鎖定版本的 MOSS-TTS 模型與編解碼器權重 |
| `scripts/install_fish_drama3.sh --download-weights` | 在 `workers/fish-drama3` 安裝 CUDA 12 函式庫與鎖定版本的 audio.cpp 伺服器，並下載約 25 GB 的 Drama 3 權重。伺服器與權重都會核對 sha256 |
| `scripts/install_service.sh` | 安裝並啟動 systemd 使用者服務 |
| `ln -sfn` | 選用，讓 `tts` 可直接從 `~/.local/bin` 執行，該目錄須在 `PATH` 中 |
| `claude mcp add`, `codex mcp add` | 註冊 MCP 伺服器。略過未使用的 agent |
| `scripts/install_agent_rules.sh` | 為 Claude Code 與 Codex 安裝 `narration` 與 `sound-effects` skill |
| `tts health` | 確認服務正在運作 |

專案路徑不可包含空格、`%`、引號或反斜線。

不加 `--download-weights` 時，`scripts/install_fish_drama3.sh` 只檢查權重並印出下載指令。沒有安裝 Drama 3 執行環境時，指定 `fish-drama3` 或未指定模型的語音請求會回傳 503 `model_not_installed`；缺少權重時，載入模型時回傳 503 `model_weights_missing`。其他模型不受影響。不使用 Drama 3 時（例如記憶體不足或授權不適用），把 `config/models.yaml` 的 `default` 改為 `moss-tts-local-v1.5` 並重啟服務。

## 安裝音效功能

音效模型因套件版本與主服務衝突，因此使用獨立環境。

```bash
UV_HTTP_TIMEOUT=600 uv sync --frozen --project workers/moss-sfx
uvx --from huggingface_hub hf download OpenMOSS-Team/MOSS-SoundEffect-v2.0 --revision e35df4d82fbe87fcd5d14e5d100e349c0c3c076d
systemctl --user restart local-tts
```

沒有安裝 worker 環境時，音效請求會回傳 503 `sfx_worker_not_installed`，語音功能仍可正常運作。

## 啟動與停止

```bash
systemctl --user restart local-tts
systemctl --user stop local-tts
systemctl --user status local-tts
journalctl --user -u local-tts -f
curl -s localhost:8765/health
```

若沒有 systemd，請在前景執行伺服器：

```bash
HF_HUB_OFFLINE=1 .venv/bin/tts-server
```

- 模型會在首次請求時載入，耗時約 10 至 20 秒，閒置 10 分鐘後卸載。
- 同一時間只載入一個模型。切換模型需數十秒，因此請將同一任務的所有語音與所有音效分批產生，也不要交錯使用兩個語音模型。
- 可透過 `config/server.yaml` 或 `LOCAL_TTS_PORT` 變更連接埠。用戶端使用 `LOCAL_TTS_URL`。

## 語音模型

只有請求明確指定時才使用 MOSS-TTS：`model: "moss-tts-local-v1.5"`，或 CLI 的 `-m moss-tts-local-v1.5`，並傳入 `language` 與 `voice`。預設模型換成 Drama 3 的原因：不指定聲音時，MOSS-TTS 生成的第一段經常無法聽懂；用中文長文、不帶聲音測試 6 個 seed，MOSS-TTS 每次都出現這個問題，Drama 3 則全部正確。

| | MOSS-TTS | Drama 3（預設） |
| --- | --- | --- |
| 輸出 | 48 kHz、雙聲道 | 44.1 kHz、單聲道；與 MOSS-TTS 的檔案格式不同，無法以 `-c copy` 直接接在一起 |
| `language` | 可傳，已知語言時最好傳 | 由模型自己辨認語言，傳了會得到 `unsupported_parameter`；可調的選項只有 `seed` |
| `[pause 1.5s]` 標記 | 停頓交給模型處理 | 服務在標記位置把文字斷開，補上長度剛好的靜音 |
| 以拼音修正讀音 | 可以 | 不行 |
| `<\|speaker:0\|>` 等控制標記 | 無 | 一律以 `unsupported_markup` 拒絕；`[laughs]` 之類的方括號標記則原封不動交給模型 |
| 聲音複製 | 只需參考錄音 | 參考錄音之外還要一字不差的逐字稿，缺逐字稿的聲音不能用 |
| 批次生成 | 以 `batch_size` 或 `LOCAL_TTS_BATCH_SIZE` 設定 | 沒有，永遠一段一段生成 |

- `config/models.yaml` 的 `cpu_expert_layers`（預設 40，範圍 0 至 40，或用 `LOCAL_TTS_DRAMA3_CPU_EXPERT_LAYERS`）是在 CPU 計算的 MoE 專家層數。層數越少越快，但用的 VRAM 越多。在 24 GB 筆電 GPU 上，40 層的顯存峰值約 10.5 至 12 GB、RTF 約 0.63 至 0.69，24 層約 19 GB、0.51，12 層 23.7 GB、0.43，已逼近上限。之後改用 30 秒段落並開啟 `cuda_perf` 再測，8 層峰值達 24.1 GB，曾讓服務因顯存不足崩潰一次。峰值比載入完成後的用量高出約 3 GB，挑層數時要另外替其他程式保留 2 GB 以上。VRAM 不足時回傳 `gpu_out_of_memory`。
- `perf_mode` 預設為 `"off"`，或設為 `"cuda_perf"`（`LOCAL_TTS_DRAMA3_PERF_MODE`）：專家層多在 GPU 時較快，同一個 `seed` 產生的音訊也會不同。在 YAML 中 `off` 必須加引號。
- 載入時以子程序啟動 audio.cpp 伺服器，監聽 127.0.0.1 的隨機埠；權重已在系統快取時約需 5 至 15 秒。在 sm_90 以後的 GPU 上，第一次載入後的第一段要多約 40 秒編譯 CUDA kernel，結果保存在 `LOCAL_TTS_CACHE_DIR` 下的 `cuda-jit/`。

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

- `-o` 必須為絕對路徑，並依副檔名決定輸出格式。
- 若目標檔案已存在會回報錯誤，除非加上 `--overwrite`。
- 預設模型 Drama 3 自己判斷語言，傳 `-l` 會被拒絕。MOSS-TTS 需要 `-m moss-tts-local-v1.5` 與 `-l`。第三行用中文問「您來自哪座城市？」，最後三個字以帶聲調數字的拼音寫出以修正讀音，這只有 MOSS-TTS 支援。
- `tts clips FILE` 接受例如 `[{"id": "s01", "text": "..."}]` 的 JSON 陣列，為每段片段寫出一個檔案。
- `tts add-voice` 註冊聲音，`-t` 填入與錄音一字不差的逐字稿，Drama 3 少了它就無法使用該聲音。沒有用 `-m` 指定模型又沒給逐字稿時，註冊會跳過 Drama 3，並在結果中說明跳過哪個模型、為什麼；若用 `-m` 指名 Drama 3 卻沒給逐字稿，則回傳 400 `transcript_required`。
- `tts unload` 只在沒有執行中或排隊中的工作時才會釋放 VRAM，否則回傳 `model_busy`。
- `tts sfx` 需要以 `-s` 指定秒數，上限為 30。

| 結束代碼 | 意義 |
| --- | --- |
| 0 | 完成 |
| 1 | 錯誤 |
| 2 | 用法錯誤 |
| 3 | 使用 `--no-wait` 或逾時後仍在處理中，工作會繼續在背景執行 |
| 4 | 多片段工作結束，但部分片段失敗或未寫入 |

## MCP 工具

| 工具 | 用途 |
| --- | --- |
| `generate_speech` | 從 `text` 產生單一音訊檔至絕對路徑 `output_path` |
| `get_speech_job` | 等待進行中的語音工作並寫出檔案 |
| `generate_speech_clips` | 在 `output_dir` 產生最多 100 個片段，每段一個檔案 |
| `get_speech_clips` | 等待多片段語音工作完成 |
| `generate_sound_effect` | 依 `prompt` 與 `seconds` 產生單一音效 |
| `get_sound_effect_job` | 等待音效工作完成 |
| `generate_sound_effect_clips` | 產生最多 100 個音效，每個一個檔案 |
| `get_sound_effect_clips` | 等待多片段音效工作完成 |
| `cancel_speech_job` | 取消語音或音效工作 |
| `list_speech_jobs` | 列出服務仍保留紀錄的工作，以便找回遺失的 `job_id` |
| `unload_model` | 沒有執行中或排隊中的工作時卸載目前的模型、釋放 VRAM，否則回傳 `model_busy` |
| `register_voice` | 以 3 至 30 秒的參考錄音註冊人聲；Drama 3 需要 `transcript`（最多 1,000 字元） |
| `list_models`, `list_voices`, `tts_status` | 唯讀查詢 |

單次呼叫預設等待 45 秒。長篇旁白會回傳 `status: "pending"` 與 `job_id` 及 `next` 欄位；請以這些參數呼叫 `next` 指定的工具，不要重送文字。所有工具都會以 `unsupported_parameter` 拒絕模型不接受的參數，例如對 Drama 3 傳入 `language`。

## 已知限制

- MOSS-TTS 有時把字唸錯，或吃掉片段最前面的幾個字。少了一整句時，段落長度會明顯變短而自動重試；句子中間少幾個字則長度看不出來，服務察覺不到。需要確保一字不漏時，用 `scripts/asr_compare.py` 把音訊轉回文字比對，再親耳聽一遍。
- 要唸的文字若和聲音參考錄音談的是相近主題，模型可能把參考錄音裡的句子混進輸出。挑參考錄音時，選內容與旁白主題無關的片段。
- 不指定 `voice` 時，同一次呼叫裡的音色一致，換一次呼叫音色就變了。要讓多段聽起來是同一人，就固定 `voice`，或把所有片段放進同一個多片段工作。
- Drama 3 的 audio.cpp 伺服器也只在 127.0.0.1 上監聽，埠號隨機、不需驗證，因此本機的其他程式都能連上。
- Drama 3 的實測只在那台 24 GB 筆電 GPU 上做過。它不接受 `<|speaker:N|>` 這類多說話人標記，也沒有串流或 `language` 參數；中文多音字沒辦法靠拼音指定讀音。
- 背景音樂與歌曲不在音效模型的適用範圍內。
