# handoff.md — Kizzy + LocalAI backend onboarding

Written 2026-12-02 15:41 CST (America/Chicago). No keys, tokens, chats, voices or private files are
stored here; never add any. Keep this file private.

## Why this repo exists

You (TJ) have been hit by repeated name changes ("Kizzy Builder"→"Kizzy Harness"; "Vanity"→
"Highclere"; folder still `KIZZY-BUILDER-LOCKED`; names in files/routes unchanged) and want a
fresh, quietly named repo for the next five projects instead of inheriting that churn. This is that
starting point: one doc, no history. Names inside this file refer to the existing project only.

## What is already on this machine (nothing to install)

- **LocalAI v4.12.1 is already installed and already running.** Binary `/usr/local/bin/local-ai`.
  Process: `local-ai run --address 127.0.0.1:8080 --models-path <KIZZY-BUILDER-LOCKED>/models
  --backends-path <KIZZY-BUILDER-LOCKED>/backends`.
  - Verified read-only: `GET /version` → `v4.12.1`; `GET /readyz` → 200; `GET /healthz` → 200;
    `GET /v1/models` → 200 `{"object":"list","data":[]}`; `GET /` → 301 → LocalAI web UI
    (`<title>LocalAI</title>`).
  - **No models are installed yet** (`models/` empty; LocalAI list empty). Backend `cpu-llama-cpp`
    is present in `backends/`. `local-ai` logged `VRAM is less than 4GB, defaulting to CPU`; this
    laptop has no GPU. CPU-only, no paid tier, nothing was started, nothing rented.
  - Nothing points at any model hub; no model was pulled; **nothing on this computer points at
    Hugging Face** (project standing rule). Add models as local files in `models/` (see
    `docs/LOCAL_TRAINING_PIPELINE.md` in the Kizzy repo); a model source that isn't a hub is
    recommended. `Kizzy.Modelfile` + Ollama (:11434, already has `moondream`) is the separate
    local path Kizzy also supports.
- **Podman is installed (4.9.3)**; no docker. But **this setup does not need Podman or Docker**:
  LocalAI runs as a native binary, and Kizzy's own `start.sh` starts it natively. A second
  Podman copy would collide on port 8080. (Kizzy's separate rootless-Podman "claw" box is another
  thing entirely; `kizzy-gate`/`kizzy-claw` containers exist, stopped.)
- **Kizzy Harness** runs on this laptop at `http://127.0.0.1:8099` (`server/server.mjs`,
  `start.sh`); `GET /api/health` returned `ok:true`, `localai.ok:true`, `localai.models:[]`,
  `provider:"local"`. **Do not restart or kill it** (`bash tools/kizzy-go.sh` is TJ's job). The
  running Kizzy was left untouched.
- Kizzy model integrity: `node tools/model-verify.mjs` → `INTEGRITY OK` ("no weight files in
  models/"); weights would be pinned in `models/manifest.json` (`server/integrity.mjs`).

## If you want the LocalAI *Desktop app* instead (the linked page)

https://localai.io/docs/start/install/desktop/ describes **LocalAI Launcher** (Electron AppImage,
`LocalAI-Launcher-x86_64.AppImage`, ~140 MB, x86-64 on this HP Ryzen; needs FUSE/`fusermount3`;
on Ubuntu-24.04-based systems it may start with `--no-sandbox` / "Sandbox off"; use
`--appimage-extract-and-run` if FUSE is missing). It installs a **native** server in `~/.localai`
(not a container), starts/stops it, shows logs/settings, has a Connect page, keeps several servers.
**Do not run it at the same time as this machine's existing `local-ai run` on :8080 / same model
folder.** Your `Podman instead of Docker` preference is already satisfied: neither is required; if
you specifically want a container on a *clean* machine, the docs' Podman equivalent of the Docker
quickstart is roughly:
`podman run -d --name localai -p 127.0.0.1:8080:8080 -v localai-models:/models localai/localai`
(verify the current image/tag on the Containers docs; **ask TJ before starting any new server or
GPU**, and nothing may point at a model hub). Not done here — would collide with the live instance.

## How Kizzy reaches LocalAI

- `LOCALAI_URL` env, default `http://127.0.0.1:8080`; provider id `local`, label "LocalAI ·
  offline"; `providers.local.baseUrl` default `<LOCALAI_URL>/v1`, `apiKey:''`; UI option
  "LocalAI · on this laptop (offline)".
- `probeLocalAI()` = `GET <LOCALAI_URL>/v1/models`; surfaced at `/api/health` as `localai`.
- Kizzy routes `local/*` (and `local/default`→KIZZY_MODEL) to LocalAI `/v1`; Ollama
  `:11434/:18434` also maps; "Local 3B" ids (`qwen2.5-3b-abliterated`, `phi-4-mini-heretic`,
  `dolphin3-qwen2.5-3b`, `qwen2.5-3b-uncensored`) noted as auto-downloaded by LocalAI on first
  use in code; Kizzy persona model `KIZZY_MODEL = dolphin3-qwen2.5-3b`, fallback
  `phi-4-mini-heretic`. **None are currently in LocalAI `models/`, so a local chat needs a model
  added before it will answer;** not verified end-to-end; no pull done (nothing-points-at-hubs).
- `start.sh` [2/4] starts native `local-ai run --address 127.0.0.1:8080 --models-path …/models
  --backends-path …/backends` **only if :8080 is not already up**; step [1/4] refuses to start
  the engine if `node tools/model-verify.mjs` fails (quarantines bad weights; currently passes
  with no weights); voice :8096; app :8099. We did not run `start.sh` (Kizzy already running).

## The existing Kizzy repo (reference; working name may change — that's why you're renaming)

- **What:** Kizzy Harness — private local agent workspace + Kizzy persona; Kizzy Highclere diffusion
  studio; Ashley project protocol; Podman "claw"; DeepSeek-on-Vultr tether. Branch
  `feat/beryl-studio-preview`; `main` base; **no push without TJ's word**; commits local, small.
- **Run:** `./start.sh` (integrity→LocalAI→voice→app→backup), `./start.sh status|stop`;
  app http://127.0.0.1:8099. **Test:** `for f in tools/tests/*.test.mjs; do node $f >/dev/null
  2>&1 || echo FAIL $f; done`. **Graph:** `graphify query "…"` before searching;
  `graphify update .` after changes; `graphify-out/graph.json`.
- **Server:** `server/server.mjs` (router/jobs; :8099, host 127.0.0.1); `LOCALAI_URL`;
  `probeLocalAI`; `DEFAULT_SETTINGS.providers.local`; `streamChatWithFallback`; `KIZZY_MODEL`.
- **Front:** plain JS `web/`; one nav `web/kizzy-nav.js`; Kizzy panel `kizzy-agent.js` /
  `kizzy-follow.js`; Kizzy Nine template `server/seven.mjs`, `docs/KIZZY_SEVEN.md`.
- **Protocol/tools:** `node tools/mzpi.mjs` (Ashley); `node tools/deepseek-brief.mjs`;
  `kizzy` CLI (`apps/kizzy-forge/.venv/bin/kizzy`); `kizzy-version [--push]`; `kizzy-relay`;
  `node tools/model-verify.mjs`; `node tools/kizzy-backup.mjs`; `node tools/kizzy-go.sh` (restart,
  TJ). Manual `docs/KIZZY_OWNERS_MANUAL.md`; full handoff `beryl-vanity/HANDOFF.md`.
- **Current task (repo):** `docs/RELAY_TASK_THEBAR.md`; v1 closed, new features are v2. (Your
  LocalAI + fresh-repo work is separate from that task.)

## Standing rules (carry into every project)

1. **No secrets in repo/docs/chat;** never read/print keys, chats, voices, `data/neocortex.json*`,
   or settings; no push/publish/delete/money/GPU-rental without TJ's explicit word; nothing points
   at Hugging Face.
2. **Never write the two-letter word** in product, docs or copy. ("LocalAI" as a proper
   product name is the project's own name.)
3. **Date + US Central time on every entry** (`TZ=America/Chicago date '+%Y-%m-%d %H:%M %Z'`).
4. **Do not restart or kill the running Kizzy server**; TJ restarts `bash tools/kizzy-go.sh`.
5. **No GPU/spend without TJ;** nothing paid started. **No erotic content;** the filter against
   sexual content involving minors stays. **Nothing covers Kizzy's face.** TJ mode stays on TJ's
   own machines. **No pushing**; Claude reviews since tag `deepseek-start`; commit locally.

## What was NOT done / unverified

- No LocalAI model installed or chat tested (no hub-pointing pull; nothing rented).
- No Podman container created for LocalAI (would conflict on :8080 with the live native instance).
- No LocalAI Desktop AppImage downloaded/started (would conflict; not requested to replace native).
- No changes to Kizzy code; Kizzy server not restarted; Kizzy chat on a local model not run.
- ~~No new GitHub repo created/pushed~~ — GitHub repo `tyronne-os/KIZZY-HARNESS-V1` created by TJ
  (2026-12-02 15:43 CST); local `origin` connected + auth verified; **pushed** `main`→origin on your word (2026-12-03 CST), scan clean.

## GitHub connection (2026-12-02 15:43 CST)

- Remote: `origin` → `https://github.com/tyronne-os/KIZZY-HARNESS-V1.git` (HTTPS; add `git remote
  add origin …` on fresh clones). Local folder `~/KIZZY-HARNESS-V1`, branch `main`, commit
  `handoff.md`. `git fetch origin` + `git ls-remote origin` OK; remote currently **empty**.
- **Sign-in auth:** `gh` CLI (`/home/nola2027/.local/bin/gh`), `gh auth status` → logged in to
  github.com as **tyronne-os**, active, protocol `https`, keyring-backed, scopes `gist, read:org,
  repo, workflow`. Git ops use that; no token pasted; nothing read from `~/.ssh`, keyring, or gh
  config; no credential file touched. (Re-auth = `gh auth login`; interactive/browser is TJ's
  step.) No push/publish without TJ's explicit word (`kizzy-version --push` exists in the other
  repo; not used here). No HF remote.
- Carried-over scar tissue: a previous repo rename + repo-name/folder mismatch caused churn; here
  folder = remote name = `KIZZY-HARNESS-V1`; keep display names inside docs separate from repo id.

## Deep-dive reference (read from KIZZY-BUILDER-LOCKED source; nothing under data/, no keys)

- **What it is:** Kizzy Harness (was Kizzy Builder) private local agent workspace + Kizzy persona;
  Kizzy Framework V1 (`docs/KIZZY_FRAMEWORK_V1.md`); **Kizzy Highclere** diffusion studio (was
  Vanity/Beryl; routes/files keep `vanity`/`beryl-vanity`); estates Loft/Château/Highclere; Kizzy
  Nine (was Seven); **THE BAR** eval; **Jev**; **Ashley** `node tools/mzpi.mjs`; V1 closed→V2;
  current task `docs/RELAY_TASK_THEBAR.md`. Package `kizzy` v1.0.0; repo `VERSION` ~1.0.157
  (read). Owner TJ (they/them). Original repo package.json `repository` field looks stale
  (mentions Kognitively-KIZZY; actual `tyronne-os/KIZZY-BUILDER-LOCKED`).
- **Server:** `server/server.mjs` ~5900-line `node:http`, no framework; `127.0.0.1:8099`
  (`KIZZY_PORT`); `data/`; `web/`; ~221 `/api/*` in ~70 groups; `firstwall.mjs` DNS-rebinding
  Host allowlist + CSRF; `nohf.mjs`; many `server/*.mjs` (providers/relay/jev/voice/sight/mind/
  memory/tj*/krewe/claw/…). **Providers:** `local`, `nvidia-*`, `huggingface`(inert/baseUrl
  empty), `kaggle`, `github`, `opencode-*`, `ngrok`, `kaggle-slot-N`; BYO `providers.mjs`; relay.
- **LocalAI** §above; **Ollama** `:11434` (+`:18434` TJ CPU; locked ports); OpenAI `/v1`;
  `Kizzy.Modelfile`; `providerCfg` fallback `LOCALAI_URL/v1`. **Model integrity:** weights
  (`*.gguf/onnx/safetensors/bin/pt/pth/ckpt/pkl`) must match `models/manifest.json` + size +
  SHA-256; else quarantine `~/.local/state/kizzy/quarantine`; `start.sh` refuses to start engine;
  `node tools/model-verify.mjs [--pin|--pin-from-hf|--json]`; `nohf.mjs` blocks hub egress; in
  checkout `models/` empty + `models/manifest.json` absent + passes. (`--pin-from-hf` exists in
  the other repo but **nothing here may point at Hugging Face**; don't use.)
- **Run/test:** `./start.sh [start|stop|status]`; steps integrity→LocalAI→voice `:8096`→app
  `:8099`→`tools/kizzy-backup.mjs`; `node server/server.mjs`; `bash tools/kizzy-go.sh [--check]`
  (TJ restart; no sudo); `node tools/bye.mjs`; `kizzy-go`, `kizzy-back`, `kizzy-launch`.
  **Tests:** `for f in tools/tests/*.test.mjs; do node $f >/dev/null 2>&1 || echo FAIL $f; done`
  (65 tests); no package test script. **Lint/standards:** `kizzy-standard`, `kizzy-spec`,
  `bar-lint`, `mzpi lint`, `seccheck`, `stealth-check`, `designcheck`, `webperf`; no eslint.
  **graphify** `query` before search / `update .` after edits; `graphify-out/` present.
- **Ashley:** `node tools/mzpi.mjs` (10 rules; spec→review→test→security→perf→shipped; activate
  before code; eta/clock; close writes `done/WO-n/`; projects `.kizzy/projects/`; roles hash-
  locked; `docs/MZ_PI.md` printed not hand-edited; `mzpi.test.mjs` 40). **kizzy-version** commit/
  `--push`(word) + `VERSION` + changelog + key/file guards. **kizzy-relay** (`--status/--reset/
  --resume/--auto`). **kizzy CLI** `apps/kizzy-forge/.venv/bin/kizzy`. **kizzy-docs**. **kizzy-
  backup**. **push-highclere.sh**→clean `KIZZY-HIGHCLERE` (snapshots; not to merge). Highclere
  container `kizzy-claw`/`kizzy-gate` rootless **Podman**, not Docker; no keys; stopped.
- **Voice:** Kokoro `:8096`, STT `:8097`, `voice.py`, no browser TTS; Chrome CDP `:9222`. **Web:**
  plain no-build; one nav `kizzy-nav.js`; Kizzy panel `kizzy-agent.js`/`kizzy-follow.js`, nothing
  covers Kizzy's face, persists across pages; `kv-*.json`. **Docs:** `docs/KIZZY_OWNERS_MANUAL.
  md`, `beryl-vanity/HANDOFF.md`, `docs/KIZZY_LEAD_LOG.md`, `docs/CHANGELOG.md`, `docs/
  KIZZY_SEVEN.md`, `docs/KIZZY_VANITY_MODELS.md`, `docs/KIZZY_HOLLA.md`, `docs/KIZZY_KREWE.md`,
  `docs/OFFLINE_BUILDER.md`, `docs/LOCAL_TRAINING_PIPELINE.md`, `docs/FACTORY.md`, `docs/
  PROJECT_PROTOCOL.md`, `docs/KIZZY_FRAMEWORK_V1.md`, `docs/KIZZY_STEALTH*.md`, `docs/
  SECURITY*`/`NETWORK_DEFENSE*`, `docs/private`. `CLAUDE.md`/`AGENTS.md`/`.claude/`/`.kizzy/`.
- **Security/rooms:** loopback only; never read/print keys, chats, voices, `data/neocortex.
  json*`, settings, `data/`, `docs/private`, `.env*`; no secrets committed; no HF; no push/spend/
  delete/GPU-rental without TJ; no sudo; do not restart Kizzy; **no two-letter word**; **no
  erotic content**; anti-CSAM filter stays; nothing covers Kizzy's face; TJ mode = TJ machines;
  Task mode safe; TJ vs Task chats separate; "say works only when a run shows it"; date + US
  Central on every entry; report what ran/failed/not verified. `docs/KIZZY_STEALTH.md`, `docs/
  NETWORK_DEFENSE_2026-12.md`, `docs/SECURITY_INVESTIGATION_2026-12-02.md`, `server/firstwall.
  mjs`, `server/nohf.mjs`, `tools/netdefense/`, `tools/stealth-check.mjs`, `kizzy-standard`.
  (Some pre-existing issues noted in the original handoff; not fixed here.)
