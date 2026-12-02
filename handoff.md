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
- No new GitHub repo created/pushed; local `git init` only. **Name this repo yourself** — choosing
  now avoids another rename trap. 
