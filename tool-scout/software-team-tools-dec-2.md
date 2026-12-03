# Software Team — Tools Audit, Dec 2, 2026

**Scout:** Tool Scout. **Ordered by Jay** (Dec 2, 2026, voice): "Does the software team need any tools to help them build what they're building?"
**Rule:** FREE ONLY. Research only — nothing adopted without Jay's pick. No signups, no installs, no accounts, no spending. $0 spent on this check.
**Verification key:** ✅ LIVE = vendor's own page read Dec 2, 2026. ✅ QUOTED = secondary source quoting the vendor's page (dated Oct–Nov 2026) — re-confirm on adoption day. ↩ REUSED = already verified Dec 2 in the team's own files (VST Phase 1 research / Dec 2 newest-free-tools report) — not re-checked here.
**Builds audited:** InstaDesk (Chrome extension, MV3, v0.5.0), Vocal VST (JUCE 9, started Dec 2), Jarvis EXE (multi-layer, v1 ~Dec 16), Website (7 pages, go-live Dec 3).

---

## 1. InstaDesk — Chrome extension (MV3, vanilla JS)

| Have | Need (gap) | Free tool that fills it |
|---|---|---|
| Chrome (unpacked testing), 61 tests passing, prompts X82 (MV3 rules) | Extension lint + packaging — catch manifest errors and forbidden patterns (eval, remote code) before they ship | **web-ext** (Mozilla) — `web-ext lint` runs Mozilla's own addons-linter; `web-ext build` packages the zip; `web-ext run` auto-reloads in Firefox. MPL-2.0, npm install, Node 22+. ✅ QUOTED (Mozilla docs + GitHub, Nov–Dec 2026) |
| Chrome DevTools (built in) | A code editor for JS + tests | **VS Code** — free, open source, no account needed for the core editor. ✅ LIVE (code.visualstudio.com, $0) |
| Node.js (runs the .js tests) | — have it | **Node.js LTS v26.14.0** — free, open source (MIT). ✅ LIVE (nodejs.org) |
| GitHub account jaygoddbeats (connected) | A visual Git client for the repos once Jay creates them | **GitHub Desktop** — free, MIT, Win/Mac, Git + LFS built in. ✅ QUOTED (desktop.github.com, Nov 2026) |
| — | UI design for the popup (shared with Video team; no design seat per Jay) | **Figma Starter** — $0, 3 Design files + 3 FigJam + 3 Slides, unlimited drafts, free for commercial work. Cap bites fast across 3 products. ✅ QUOTED (Figma pricing/help, Sep–Oct 2026). **Penpot** — $0 cloud, unlimited files, up to 8 editors, 10 GB, 7-day history; the overflow when Figma's 3-file cap bites. ✅ QUOTED (penpot.app/pricing, Nov 2026) |
| — | Screen recording for demos + bug repros | **OBS Studio** — free, GPLv2, no paid tier, no watermark, Win/Mac/Linux. ✅ QUOTED (obsproject.com, Nov 2026) |
| — | Crash/error reports from the extension once live | **Sentry Developer** — $0, 1 user, 5,000 errors/mo, 5M spans, 50 replays, 30-day retention; over-quota events are dropped, never billed. ⚠️ Pricing model switches to credits Dec 8, 2026 — re-confirm before adopting. ✅ QUOTED (sentry.io/pricing, Oct–Nov 2026) |

## 2. Vocal VST — JUCE 9 vocal strip (VST3 + CLAP + AU, Mac + PC)

| Have | Need (gap) | Free tool that fills it |
|---|---|---|
| JUCE 9 Starter (free ≤ $20k revenue, verified live Dec 2) + Pamplejuce (MIT) + clap-juce-extensions (MIT) + Catch2 + Melatonin Inspector ↩ REUSED (research-phase1.md §1) | A Windows C++ compiler — no Windows VST build without one | **Visual Studio Community** — free for individual developers (and teams <5 devs / <$1M revenue). Current train is VS 2026 (v18); VS 2022 supported to Jan 2027. Pin VS 2022 for now — JUCE 9 docs reference it; verify VS 2026 support before switching. ✅ QUOTED (Microsoft pricing, Oct–Nov 2026) |
| CMake in the Pamplejuce stack ↩ REUSED | A Mac compiler — no Mac AU/CLAP build, and no auval, without one | **Xcode** — free in the Mac App Store (~10 GB, needs a free Apple Account). Apple Developer Program ($99/yr) is NOT needed for local builds — only for App Store submission / notarization later. ✅ LIVE (apps.apple.com, Price: $0) |
| pluginval (GPLv3) + clap-validator + auval + VST3 validator + Catch2 ↩ REUSED (research-phase1.md §1 — already chosen, wired into Pamplejuce CI) | — have the QA gate | **pluginval** — prebuilt binaries, strictness ≥5, GitHub Actions `Tracktion/pluginval/validate@v2`. **clap-validator** — free-audio, validate + fuzzing, `cargo install clap-validator`. ✅ QUOTED (GitHub repos, Nov–Dec 2026) |
| FL Studio (Jay's DAW, test host) + Cakewalk Sonar (free DAW, Dec 2 report #24) ↩ REUSED | — have two test hosts | — |
| MAutoPitch (MFreeFXBundle, Dec 2 report #10) as the autotune benchmark ↩ REUSED | — | — |
| VS Code / CMake / GitHub Desktop (see §1) | UI design for the plugin — must look AMAZING, not AI; Jay approves the exact look | **Figma Starter / Penpot** — same pair as §1. For the VST UI, Figma is the industry standard; Penpot is the unlimited-files overflow. ✅ QUOTED (see §1) |
| GitHub Actions (Pamplejuce template) ↩ REUSED | CI minutes — macOS runners are the budget risk | **GitHub Actions** — free + unlimited on PUBLIC repos; private repos get $12/mo included compute on Free (≈2,000 Linux min / ≈1,200 Windows / ≈190 macOS). Repo visibility (public vs private) is a Mike/Jay decision — public makes CI $0. ✅ QUOTED (GitHub billing docs, Nov 2026) |

**Not a tool gap — open verification:** Pamplejuce + JUCE 9 support is UNKNOWN (docs reference JUCE 8.x — verify the template's JUCE 9 branch/tag before adopting; fallback JUCE 8.0.14). ↩ REUSED (research-phase1.md §1).

## 3. Jarvis EXE — multi-layer desktop app (Python + PyInstaller + Wine)

| Have | Need (gap) | Free tool that fills it |
|---|---|---|
| Python 3.12, PyInstaller, Wine + wineprefix, smoke-test, venv — EXE build already proven (244 MB, Dec 2) ↩ REUSED | A Windows build route if Wine keeps failing | **GitHub Actions Windows runners** — free on public repos; private repos draw from the same $12/mo compute (≈1,200 Windows min). Same visibility decision as §2. ✅ QUOTED (see §2) |
| VS Code (free editor) | Crash reports from the EXE once Jay tests it on his laptop | **Sentry Developer** — same free tier as §1 (5,000 errors/mo, 1 user). Fits a single-user desktop app. Re-confirm the Dec 8 credit-model change first. ✅ QUOTED (see §1) |
| — | Screen recording of the test pass on Jay's laptop | **OBS Studio** — free, GPLv2. ✅ QUOTED (see §1) |
| — | HUD/UI polish design | **Figma Starter / Penpot** — same pair as §1. ✅ QUOTED |
| GitHub account (connected) | Visual Git client | **GitHub Desktop** — free, MIT. ✅ QUOTED (see §1) |

## 4. Website — 7 pages, go-live Dec 3

| Have | Need (gap) | Free tool that fills it |
|---|---|---|
| 7 pages built, prompt X92 (Cloudflare deploy), VS Code | **No tool gap.** The blocker is Jay's Cloudflare sign-in (Dec 3), not a missing tool. | — |
| — | Page mockups if a redesign comes | **Figma Starter / Penpot** — same pair as §1. ✅ QUOTED |

---

## Top 5 — adopt first, in order

1. **Visual Studio Community** — the Windows C++ compiler. Without it there is no Windows VST build at all. Free for individuals; pin VS 2022 for now.
2. **Xcode** — the Mac compiler + auval. Without it there is no Mac AU/CLAP build at all. Free in the Mac App Store.
3. **VS Code** — the one free editor for all four builds (extension JS, VST C++, Jarvis Python, website HTML). Free, open source, no account needed.
4. **web-ext** — extension lint + packaging for InstaDesk. Catches MV3 violations (eval, remote code) before they ship. Free, Mozilla.
5. **Figma Starter (+ Penpot as overflow)** — UI design for the VST (must look amazing, not AI), the InstaDesk popup, and website mockups. Figma is the standard; its 3-file cap bites across 3 products, so Penpot (unlimited files, $0) is the overflow.

**Next after the top 5:** OBS Studio (screen recording for demos + test passes) → Sentry Developer (crash reports for Jarvis + InstaDesk, 1 user, re-confirm Dec 8 pricing change) → Node.js LTS (runs InstaDesk's JS tests + web-ext) → GitHub Desktop (visual Git) → CMake (already in the VST stack — BSD-3, free). **Already held, do not re-adopt:** JUCE 9 Starter, Pamplejuce, pluginval, clap-validator, PyInstaller + Wine, DaVinci Resolve Free, Cakewalk Sonar, MAutoPitch.

---

## NEEDS JAY — not tool gaps, Jay-only steps (never presented as tools to adopt)

- **GitHub repos `instadesk` + `jay-godd-beats-docs`** — Jay creates them himself (empty, private, no README). Still open.
- **Throwaway Instagram account** — Jay creates it himself. Needed for InstaDesk Phase 1b live tests (and the DM-tool standbys).
- **Cloudflare sign-in** — Dec 3, website go-live. Deploy prompt X92 is ready.
- **Mixamo sign-up** — free Adobe ID (Jarvis character movement).
- **DaVinci Resolve Free** — download on Jay's GPU machine.
- **Free Gemini API key** — Jay enters it himself at Jarvis first launch (Jarvis cannot talk without it).
- **Google Drive for Desktop sync** — on Jay's laptop (Jarvis shared memory).
- **JUCE selling entity** — individual vs company. The $20k Starter ceiling counts ALL company revenue from all sources — beat income could count. Decide before launch.
- **VST price (Q5)** — Jay's call. Never invented.
- **GitHub repo visibility** — public vs private. Public makes CI $0; private draws from $12/mo compute (≈190 macOS min is the tight one).
- **Extra VST effects list** — Jay picks which of de-esser / saturation / doubler / chorus / gate / transient shaper / widener make the cut.
- **Reference hardware for a sampled character layer** — Jay/coordinator confirm whether any exists; if none, v1 ships the synthetic layer.

## NOT free — future paid decisions, do NOT adopt now

- **Apple Developer Program ($99/yr)** — needed for macOS notarization + App Store submission at launch, not for local builds.
- **Windows code-signing certificate (~$200+/yr)** — needed to sign the VST installer + Jarvis EXE at launch, not now.
- **Chrome Web Store developer registration ($5 one-time)** — only if InstaDesk is ever listed in the store; no store submission in Phase 1b.

---

## Sources

- Vendor pages read Dec 2, 2026: code.visualstudio.com (VS Code, $0), apps.apple.com/us/app/xcode/id497799835 (Xcode, $0), nodejs.org/en/download (Node.js LTS v26.14.0).
- Secondary reads quoting vendor pages, Oct–Nov 2026: Microsoft Visual Studio pricing (Community free for individuals), Figma pricing/help (Starter $0, 3 files), penpot.app/pricing (Professional $0, unlimited files), obsproject.com (OBS, GPLv2), sentry.io/pricing (Developer $0, 5,000 errors/mo), GitHub billing docs ($12/mo compute on Free), mozilla/web-ext (MPL-2.0), Tracktion/pluginval (GPLv3), free-audio/clap-validator, cmake.org (BSD-3), desktop.github.com (MIT).
- Reused, verified earlier Dec 2: `~/workspace/ai-teams/instadesk-vst/research-phase1.md` §1 (JUCE 9 Starter terms, Pamplejuce, validators, CI), `~/workspace/ai-teams/tool-scout/newest-free-tools-skills-dec-2.md` (#10 MAutoPitch, #20 Audacity, #24 Cakewalk Sonar, #26 CapCut/DaVinci note).
- Re-confirm on adoption day: Sentry's Dec 8, 2026 credit-model change; Figma/Penpot file caps; VS 2026 vs JUCE 9 support.

---

## Adoption log — Dec 2, 2026

**Ordered by Jay** (Dec 2, 2026, voice): "Do everything." + "Don't be afraid to use GitHub" + (later the same day) "Do what you can right here." **Coordinator:** adoption agent. $0 spent, nothing published, nothing sent to anyone. No account changes beyond what is named here. Free only, always.

**⚠️ VISIBILITY CHANGE — READ FIRST, JAY:** the original spec said the two GitHub repos should be **private**. They were specified **PUBLIC** instead, per the adoption brief, because private repos on the Free plan draw CI compute from a $12/mo included allowance (~2,000 Linux min / ~1,200 Windows / ~190 macOS min) and the standing rule is free-only — public repos get unlimited free GitHub Actions minutes ($0 CI). **You can flip either repo private later with one click** (repo Settings → Danger Zone → Change visibility) if you ever want to; nothing about the code changes. If you flip to private, the $12/mo compute cap applies and the ~190 macOS minutes become the tight one.

**Environment note:** this VM is Ubuntu 24.04 Linux. A service restart mid-job reverted everything installed outside `/home` (the VS Code install, the global web-ext install, the apt package lists) — all of it was re-installed and re-verified afterwards. Durable artifacts live in `/home`. `/tmp` is a 512 MB tmpfs that filled up during downloads — downloads go in `~/workspace`, never `/tmp`.

### ADOPTED — installed/configured/verified working on this VM

1. **VS Code 1.148.0** — installed from the official .deb (`~/workspace/code-stable.deb`, kept for reinstalls). Verified: `code --version` → 1.148.0, Microsoft repo file `vscode.sources` present. **Extensions installed and verified via `--list-extensions`:** Python 2026.11.2026110601 (+ bundled debugpy, Pylance, python-envs), C/C++ 1.36.0, ESLint 3.0.34, CMake Tools 1.26.0, GitLens 2026.12.20412. Quirks found and solved: (a) first `.deb` install hung ~9 min — the postinst waits on an interactive prompt ("Add Microsoft apt repository? [yes/no]") with no TTY; recovered by killing the postinst and running `dpkg --configure -a` with `DEBIAN_FRONTEND=noninteractive`; the reinstall with that flag completed clean. (b) This VM runs as root, so VS Code requires `--no-sandbox --user-data-dir /home/hatch/.config/Code` — extensions live under `/home/hatch/.config/Code/extensions`. (c) `code --install-extension <id>` from the Marketplace failed repeatedly ("aborted", "socket hang up") — the CLI download path is unreliable through this proxy; the working route was downloading proper zip `.vsix` files via the Marketplace gallery API with `curl --compressed --retry` and installing from the local files. Manual folder extraction did NOT register until installed via the CLI (VS Code tracks installs in `extensions.json`).
2. **Node.js LTS v24.22.1** (npm 10.9.4) — already in the image, verified. Meets web-ext's Node 22+ requirement; runs InstaDesk's JS tests.
3. **CMake 3.28.3** — already in the image, verified. In the VST (Pamplejuce) stack.
4. **Git 2.43.0** — already in the image, verified. The Linux Git route (see GitHub Desktop below).
5. **web-ext 10.8.0** — installed LOCALLY in `~/workspace/inssist-like-app/` (`npm install`; `package.json` devDependency + `npm run lint` / `npm run build`). Local install is deliberate: a global `npm install -g web-ext` was wiped by the Dec 2 service restart; the local install lives in `/home` and survives restarts. Verified: `npm run lint` reproduces the baseline (2 errors / 0 notices / 7 warnings); `npm run build` produces `dist/instadesk_instagram_desktop_studio-0.5.0.zip`. **Lint findings on v0.5.0 (filed in `LINT-NOTES.md`):** the 2 errors are Firefox-only, NOT Chrome problems (service-worker fallback key, add-on ID) — accepted baseline, do not "fix" by changing the manifest for Firefox. 6 `innerHTML` warnings are real code findings for the InstaDesk team to triage. **No `eval`, no remote code, no forbidden MV3 patterns found** — the MV3 check that matters is clean. Gate rule: fail the build only on NEW Chrome-relevant errors.
6. **OBS Studio 30.0.2.1** — `apt install obs-studio`, verified `obs --version` → 30.0.2.1, package `ii`. For build demos / screen capture / test passes.
7. **Pamplejuce + JUCE 9 — VERIFIED, no fallback needed.** Pamplejuce `main` is JUCE 9-based since Aug 16, 2026 (PR #200, "JUCE 9 and Multi Product support", merged commit `ca3cae0`; README: "Uses JUCE 9.x as a git submodule"). **Pinning caveat:** the template tracks JUCE's `develop` branch, not a release tag — after scaffolding, the VST team must re-pin the `JUCE/` submodule to a tag (`cd JUCE && git checkout <tag>`). Recommended pin: **9.0.6** (current latest; 9.0.4 also exists). Fallback **JUCE 8.0.14 exists** as a tag but is not needed.
8. **Sentry Developer — VERIFIED FREE, account not created.** Re-confirmed live Dec 2 on sentry.io/pricing + docs.sentry.io/pricing: Developer plan $0, 1 user, unlimited projects, 5,000 errors/mo, 5M spans/mo, 50 replays/mo, 5 GB logs/mo, 30-day retention; over-quota data is dropped, never billed. **The Dec 8, 2026 change is Seer-only** (Sentry's AI agent moves to a credit wallet; Issue Scans from $0.003/run, Fixes $1.00/run) — the free Developer tier does not change. Setup plan filed: `~/workspace/ai-teams/tool-scout/sentry-setup-dec-2.md` (signup steps + 2 projects: `jarvis-exe` Python, `instadesk-extension` JS). **Guardrails:** stay on 1-user Developer (a 2nd user forces Team $26/mo), do NOT enable Seer, do NOT add a card; let the 14-day Business trial auto-revert to free Developer.

### DOCUMENTED-AS-MACHINE-STEPS — physically cannot run on this Linux VM (no faking)

- **Visual Studio Community (Windows-only compiler)** — steps filed: `~/workspace/ai-teams/tool-scout/machine-steps-vs-xcode-dec-2.md`. Pin **VS 2022** (JUCE 9 docs reference it); workload "Desktop development with C++"; verify with `cl` + `cmake --version`. **Wine cannot compile MSVC code:** Wine runs prebuilt EXEs (Jarvis EXE build under Wine is proven) but the MSVC compiler + Windows SDK do not run under Wine — do not attempt it. $0 alternative: GitHub Actions Windows runners (VS preinstalled, free on public repos).
- **Xcode (Mac-only)** — steps in the same file. Free in the Mac App Store (~10 GB, free Apple Account); `xcode-select --install`; verify with `xcodebuild -version` + `auval -h`. No Apple Developer Program ($99/yr) needed for local builds — only for App Store/notarization at launch.
- **GitHub Desktop — no official Linux build.** Verified Dec 2 via GitHub's own docs/README: Windows + macOS only ("Linux is not yet supported"). The community fork (`shiftkey/desktop`) exists but was **NOT adopted** — unofficial, lags official releases. Linux route is the already-installed **git CLI 2.43.0**. Official install for Jay's Windows/Mac machine: `winget install github-desktop` (Windows) or `brew install --cask github` (macOS), free, MIT.
- **Figma Starter + Penpot — verified free, accounts NOT created.** Verified live Dec 2: Figma Starter $0 (unlimited drafts, UI kits, 150 AI credits/day up to 500/mo; 3-file cap per Figma help docs — re-confirm in-app); Penpot Professional cloud $0 (no file limits, up to 8 editors, 10 GB, 7-day history). **Accounts need Jay's email signup + password in a browser** — the agent has no live browser here and never sets a password for Jay. Setup plan filed: `~/workspace/ai-teams/tool-scout/figma-penpot-setup-dec-2.md` — the 3-file Figma allocation (1. VST UI, 2. InstaDesk popup, 3. website mockups), Penpot as the unlimited-files overflow, guardrails (never pay for Professional to lift the cap; don't burn the 500/mo AI credits on bulk generation).

### SKIPPED / BLOCKED — with exact reason

- **GitHub repos `instadesk` + `jay-godd-beats-docs` — creation BLOCKED by the connector.** Tried twice via the connected GitHub account (jaygoddbeats) with the MCP `create_repository` tool (public, `autoInit: false`): both refused with `failed to create repository: POST https://api.github.com/user/repos: 403 Resource not accessible by integration` — retried with `--account`, same 403. The Muse GitHub App integration token cannot create repositories under a user account. `gh` CLI is installed but NOT logged in, and starting a new auth flow (`gh auth login` / device auth / PAT) is prohibited by the connector's own rules. Verified neither repo exists (search `user:jaygoddbeats` → 0 results for both). **Nothing was pushed — there is no target repo, and nothing was faked.** Full plan filed: `~/workspace/ai-teams/tool-scout/github-repos-push-plan-dec-2.md` — Jay's browser steps (~2 min: create both repos public, empty, no README; then add them to the Muse GitHub App installation so pushes work), the exact file lists, and the push commands. **Ready to push the moment the repos exist:** InstaDesk code verified current (disk `extension/` matches the v0.5.0 release zip byte-for-byte, `diff -r` clean) → `instadesk` (extension code + 3 test files + `package.json` + `LINT-NOTES.md`); docs → `jay-godd-beats-docs` (InstaDesk README/SPEC/AUTOPILOT/LINT-NOTES + this audit).
- **Figma / Penpot / Sentry accounts** — blocked as above (browser signup + password). Setup docs filed; each is a Jay one-tap free signup, no card.
- **NOT touched (per brief — NEEDS JAY or not free):** Apple Developer Program ($99/yr), Windows code-signing cert (~$200+/yr), Chrome Web Store registration ($5), JUCE selling-entity decision ($20k Starter ceiling counts all company revenue), VST price, Mixamo sign-up, Cloudflare sign-in, DaVinci Resolve download, Gemini key, Google Drive for Desktop sync, throwaway IG account creation.

