# Masterclass: Kizzy Harness — spec-driven, instant-render, hands-free, end-to-end

Written 2026-12-03 15:24 CST. No secrets. Companion to `handoff.md`. Honest scope at end. **Not** a
claim that anything is tested; say-works-only-when-a-run-shows-it. Kizzy Harness only (not the
diffusion studio); providers named are *wired*, not *verified*.

## What you actually have (read from source; not run this turn)

Kizzy Harness = private local agent workspace + Kizzy persona on `127.0.0.1:8099`
(`server/server.mjs`, `web/`, `start.sh`, `bash tools/kizzy-go.sh` to restart — **TJ**, not me). No
framework, no build; plain pages. One nav; Kizzy panel on every page, draggable, **nothing covers
Kizzy's face**; Kizzy Nine; **Ashley** protocol; **THE BAR** eval; **kizzy CLI** + **kizzy-relay**;
**Kizzy Framework V1**; **firstwall** + **nohf** + no secrets; `kizzy-version`; `kizzy-standard`;
`graphify`. V1 closed → V2. Current repo task `docs/RELAY_TASK_THEBAR.md`.

## The masterclass, in layers (what to demo, what to require)

### 0. One-command bring-up
`./start.sh` → model integrity → LocalAI `:8080` → voice `:8096` → app `:8099` → snapshot.
`bash tools/kizzy-go.sh` restart (TJ). **Don't run two writers; quiet repo; no concurrent task.**

### 1. Spec-driven, not prompt-driven ("fixed line spec > build > review > test > security > perf")
- **Ashley** `node tools/mzpi.mjs`: `new` → `activate` (spec **with tests**, reviewed, activated
  *before* code) → `build` → `review` → `test` → `security` → `perf` → `shipped`; `lint`; `seal`;
  `eta/clock`; `close` → `done/WO-n/` + code review; `.kizzy/projects/`; **ask, don't add.**
- `kizzy-spec`, `kizzy-forge` (`kizzy` CLI: intake→…→replay; refuses downloads/hub names; GPU
  `--approve "TJ: …"`), `kizzy-standard`, `kizzy-version`. **One writer per file.**
- **Kizzy Nine** fixed output (`PRIMA_DONNA…NEGATIVE`) + `kizzy-director`; `docs/KIZZY_SEVEN.md`.
- **THE BAR** `node tools/...`; `kizzy-forge` `bar-*`; **Jev** + DeepSeek judges.

### 2. Instant rendering + intelligent design (still honest)
- Live app is already running; **no restart needed for `web/` edits**; `browser.reload` to see.
- **`.kizzy/DESIGN.md`** design constitution; `GET /api/design-md`; **✨ Enhance** injects §6;
  `/api/route-model`; **Kizzi** + **Kizzy logo** rules; **nothing covers Kizzy's face.**
- `graphify` + `kizzy-docs`; `kizzy-standard`. **We opened live tab; screenshot taken but I can't
  view images.**
- (Diffusion "instant render" lives in Kizzy Highclere — **you said not that**; Kizzy Harness
  itself is the operator UI, not the renderer. Honest.)

### 3. Hands-free
- **Voice:** Kokoro `:8096`, STT `:8097`, "Hold to talk", voice replies, **Stealth** cut-off,
  TJ vs Task separate, no browser TTS. **No erotic.** **Kizzy** panel on every page; nothing covers
  her; persists across pages; reads page, never password fields. `docs/KIZZY_HOLLA.md` etc.
  **Not re-tested this turn; voice services present.**

### 4. Providers — **NVIDIA NGC NIM, NVIDIA Enterprise, Vultr** (not Kizzy Highclere; no HF)
- **`nvidia-nim`** — "NVIDIA NGC NIM", `https://integrate.api.nvidia.com/v1`. 
- **`nvidia-enterprise`** — "NVIDIA Enterprise", `https://integrate.api.nvidia.com/v1`.
- **`vultr`** + **`vultr-inference`** — Vultr; `server/vultr-live.mjs`, Vultr watcher; **kizzy-
  relay**; `docs/VULTR*`. 
- Provider keys are **never read/printed**; you add them in Settings; nothing here points at a
  model hub; **nothing pushed with keys.** **No key was verified; no model call was run.**
- **kizzy-relay** routing exists (`--status/--reset/--resume/--auto/--only-deepseek/--spec`);
  project default currently `opencode-go2` + NVIDIA fallback + `vultr-inference`. **Your requested
  order (NVIDIA NGC NIM → NVIDIA Enterprise → Vultr) isn't auto-applied; you'd configure relay/
  provider order; not changed; not tested.** **No GPU rental; no spend; no money; ask first.**
- **LocalAI** `:8080` `local` provider exists + model integrity; **no model in LocalAI**;
  Ollama `:11434`. 

### 5. CLI (and for me)
`kizzy` (forge), `kizzy-spec`, `kizzy-standard`, `kizzy-docs`, `kizzy-version [--push]`, `kizzy-
relay`, `kizzy-go`, `kizzy-backup`, `kizzy-back`, `kizzy-launch`, `kizzy-forge`, `node tools/
mzpi.mjs`, `graphify`, `node tools/model-verify.mjs`, `node tools/stealth-check.mjs`, `node tools/
kizzy-go.sh`. Test loop `for f in tools/tests/*.test.mjs; do node $f >/dev/null 2>&1 || echo FAIL
$f; done`. **`kizzy-go`/`kizzy-version --push` are TJ's; no `sudo`; no push without word.**

### 6. Enterprise architecture (the honest gap you named)
Present: firstwall, nohf, `kizzy-version` guards, `kizzy-standard`, `kizzy-spec`, Ashley, relay,
`kizzy-sec-*`, `netdefense`, private memory, loopback, no-secrets, tests, `graphify`, one-writer,
`KIZZY-HIGHCLERE` clean mirror, `KIZZY-HARNESS-V1` clean repo. **Missing / not yet enterprise-
grade (not built, not verified):** no restart-now button for me; concurrent writers; no clean-
snapshot guarantee under load; provider-key hygiene is on you; no signed artifacts/SBOM; no
multi-user RBAC; no audit guarantee; no green full suite (`kvpipeline` concurrency reds known);
no paid GPU; no model in LocalAI; no HF. **V1 closed → build in V2.**

## What was NOT done (honest scope)
No restart; no provider called; no key read; no GPU; no push of original history; no HF; no model
pull; no erotic; no two-letter word; no verified green; no enterprise build. **Run it; only then
call it a masterclass that runs.**
