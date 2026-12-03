# InstaDesk — Instagram Desktop Studio (working title)

An INSSIST-like Chrome extension that turns instagram.com into a full desktop
client for creators: post and schedule from your computer, download media,
track unfollowers, spot bots, and (later) grow on autopilot.

**Status:** v0.5.0 — Phase 1 prototype + Autopilot dry-run (visit model, up to 1,000 actions/day) with auto target niche + Safe unfollow dry-run. See [SPEC.md](SPEC.md) for the full
product spec, phased roadmap, honest risks, and monetization sketch. Autopilot
design lives in [AUTOPILOT.md](AUTOPILOT.md).

Built from scratch. No INSSIST code was copied; its open-source MCP server was
reference for ideas only.

---

## What works so far (Phase 1)

- **Compose UI** — popup with caption box (2200-char counter, Instagram's
  limit), post type (post / reel / story / carousel), media picker, and a
  schedule date/time.
- **Scheduled-posts queue** — items persist in `chrome.storage.local`, so they
  survive closing the browser. Drafts (no date) and scheduled items both work.
- **Scheduling logic** — a background service worker checks the queue every
  minute (via `chrome.alarms`) and flags items whose time has come, firing a
  browser notification: *"scheduled post is due"*.
- **Queue management** — view upcoming items, see Due / Scheduled / Draft
  status, delete items.
- **Media handling** — files under 1 MB are stored inline with the queue item;
  larger files are recorded by name only for now (full upload comes with
  publish in Phase 1b).

## What does NOT work yet

- **Publishing to Instagram.** The prototype proves the UI, queue, and
  scheduling logic only. Nothing is posted to Instagram, and the extension
  never touches your account or credentials. Publish (Phase 1b) will come via
  a content script that drives instagram.com's own create flow — tested on a
  throwaway account first, never your main one.
- **Live autopilot.** Autopilot is a **dry-run simulation only** (see below).
  It plans engagement and shows what it *would* do. No like is ever executed
  on a real account — the live execution path does not exist in this build.
- **Live unfollow.** The cleanup is also **dry-run simulation only** (see
  below). No real unfollow is ever executed — the live execution path does
  not exist in this build.

## Autopilot — dry-run only (Phase 3, simulation)

Autopilot visits one account at a time in your niche, likes 2–4 of that
account's pictures, then moves on to the next account — up to 1,000 likes
a day, matching how the original program's autopilot works. It skips
private accounts and accounts you already follow. Because aggressive
automation gets Instagram accounts flagged or banned, this build is
**simulation first**:

- **Toggle (default OFF).** Nothing is planned — or even previewed — until
  you turn autopilot on. Turning it on only arms *planning*; it cannot
  execute anything.
- **Visit model.** A plan is a sequence of account visits: 2–4 likes on
  one account (5–15 seconds apart), a 30–120 second pause, then the next
  account. Likes are grouped per account, in order — never scattered
  one-like-per-account across many accounts. Private accounts and accounts
  you already follow are never targeted.
- **Daily budget (50–1,000, default 1,000).** The budget is the master cap.
  **Warning: 1,000 actions a day is far above what Instagram normally
  tolerates, and is the behaviour most likely to trigger an action block
  or a ban.** The budget goes that high only because the original program
  works that way. If this ever runs live, start low on a throwaway
  account — never your main @therealjaygoddbeats account.
- **Auto target niche (default ON).** You no longer have to type hashtags
  by hand. Autopilot works out your niche from your recent captions —
  Trap, Hip-Hop, R&B, Dancehall, Club or Drill — and targets that lane.
  The popup shows the detected niche with its reason, e.g. *"Detected:
  Trap — 4 of your last 6 captions"*. The captions are a small editable
  list in the popup (one per line); the extension reads no live Instagram
  data. When detection is unsure (empty, weak, or tied captions) it falls
  back to the preset you picked (default: Trap), and typing hashtags in
  the manual field overrides auto niche completely. Changing the niche
  re-plans the dry-run automatically when a plan is on screen.
- **Dry-run.** Click **Run dry-run** and the engine plans a day of visits
  inside hard safety caps and shows the plan as a log grouped by visit:
  visit number, how many pictures, simulated target, source hashtag,
  niche used. Every line reads "would" — e.g. *"14:32 — Visit 3 — Would
  like 3 pictures on @prodby_kai23 (via #trapbeats · niche: Trap)"*.
  Nothing was executed.
- **Safety limits enforced by the planner** (see [AUTOPILOT.md](AUTOPILOT.md)
  for the full model): daily budget (default 1,000, max 1,000), 2–4 likes
  per visit, randomized 5–15s delays inside a visit, 30–120s pauses
  between accounts, max 80 likes per session with 10–20 min rests, no
  actions 00:00–07:00 or after 23:00, and only accounts that look real
  (profile pic, 10+ posts, sane follower ratio) — never private, never
  accounts you already follow.
- **What it never does:** no auto-comment, no auto-DM, no follows or story
  views in the visit model, no mass actions, no unfollow churn.
- **Kill switch.** One click cancels the whole plan, clears the log, and
  forces the toggle OFF.
- **All targets are simulated** — generated placeholder usernames, not real
  accounts. No Instagram data is read and no request is made to Instagram.

Try it: open the popup → Autopilot section → turn it on → the niche
should already read **Trap** (auto-detected from the sample captions) →
keep the default 1,000-action budget → **Run dry-run** → read the plan
(grouped by visit) → **Kill switch** to clear it. Try pasting R&B captions
into the captions box and watch the niche flip to R&B and the plan re-plan;
type hashtags in the manual field and watch it switch to Manual.

Tests: `node tests/autopilot.test.js` (21 tests) proves the budget cap,
visit grouping, private / already-followed skip rules, delays, sessions,
night window, kill switch, and toggle-off refusal.
`node tests/niche.test.js` (17 tests) proves detection, fallback, manual
override, preset use, and the niche on plans.

## Safe unfollow non-followers — dry-run only (Phase 3, simulation)

Mass unfollowing is one of the fastest ways to get an Instagram account
action-blocked, so this feature is built around restraint. It scans a
**simulated** following list and flags accounts you follow who don't follow
you back — then plans a small, slow, approved batch. See
[AUTOPILOT.md](AUTOPILOT.md) §8 for the full design.

- **Scan.** Click **Run scan (dry-run)** and the engine checks a simulated
  following list against the safety filters. An account is flagged only when
  it doesn't follow you back, isn't on the keep list, was followed at least
  14 days ago, has no recent DM with you, and (by default) isn't verified.
  Each flagged account shows its reason in plain words, e.g. *"doesn't
  follow you back · followed 60 days ago"*.
- **Keep list.** Add collaborators, friends, and anyone you want to keep —
  they never appear in the results. The list starts empty.
- **Review before anything.** Nothing is queued until you tick the
  checkboxes and hit **Approve selected**. Unapproved accounts are never
  queued.
- **Batch safety limits enforced by the planner:** max 20 unfollows a day
  (settable 5–30), spaced 3–10 minutes apart, only between 08:00 and
  22:00, max 1 batch per day. Anything that doesn't fit is deferred, never
  squeezed in.
- **Kill switch.** The autopilot kill switch also clears any approved
  unfollow queue.
- **All accounts are simulated** — generated placeholder usernames, not real
  accounts. No Instagram data is read and no request is made to Instagram.

Try it: open the popup → Clean up follows → keep the default 20-a-day cap
→ **Run scan (dry-run)** → tick a few accounts → **Approve selected** →
read the planned batch ("Would unfollow @user · +6 min") → hit the
autopilot **Kill switch** and watch the queue clear.

Tests: `node tests/unfollow.test.js` (23 tests) proves mutuals, keep-list,
grace-period, recent-DM, and verified accounts are never flagged, plus the
daily cap, the 08:00–22:00 window, 3–10 min spacing, one batch per day,
approval-only queueing, and the kill switch.

## How to load it (unpacked) in Chrome

1. Open Chrome and go to `chrome://extensions`.
2. Turn on **Developer mode** (toggle, top right).
3. Click **Load unpacked**.
4. Select the `extension/` folder inside this project
   (`~/workspace/inssist-like-app/extension/`).
5. The gold **ID** icon appears in your toolbar. Click it to open the popup.

To reload after editing a file: go back to `chrome://extensions` and click the
refresh icon on the InstaDesk card. (Service-worker changes sometimes need the
"Service Worker" link → Inspect → reload, or toggling the extension off/on.)

## Try it

1. Click the InstaDesk icon, write a caption, pick a type, attach a small
   image, set a schedule time 2 minutes from now, and hit **Save to queue**.
2. Close the popup. Within a minute of the scheduled time you should get a
   notification and the item flips to **Due** in the queue.
3. Save another item with no date — it stays as a **Draft**.
4. Delete items with the **Delete** button. Open DevTools on the popup
   (right-click the popup → Inspect) to watch `chrome.storage.local` updates.
5. Try the Autopilot dry-run: scroll to the Autopilot section, turn it on,
   keep the default 1,000-action budget, and hit **Run dry-run**. Read the
   "would" log (grouped by account visit), then hit **Kill switch** and watch
   the plan clear and the toggle flip off. Try the auto niche: the niche should
   read **Trap** from the sample captions — paste R&B captions in and watch it
   flip to R&B and re-plan.
6. Try the safe unfollow: scroll to Clean up follows, keep the default
   20-a-day cap, hit **Run scan (dry-run)**, tick a few accounts, and hit
   **Approve selected**. Read the planned batch, then hit the autopilot
   **Kill switch** and watch the queue clear too.

## Project layout

```
inssist-like-app/
├── SPEC.md                  # product spec, phases, risks, monetization
├── AUTOPILOT.md             # autopilot design: targeting, safety model, auto niche, safe unfollow, live-test plan
├── README.md                # this file
├── tests/
│   ├── autopilot.test.js    # 21 engine tests — run: node tests/autopilot.test.js
│   ├── niche.test.js        # 17 auto-niche tests — run: node tests/niche.test.js
│   └── unfollow.test.js     # 23 safe-unfollow tests — run: node tests/unfollow.test.js
└── extension/               # loadable MV3 extension
    ├── manifest.json
    ├── popup.html / popup.css / popup.js
    ├── autopilot.js         # dry-run simulation engine (no chrome.* deps)
    ├── unfollow.js          # safe-unfollow simulation engine (no chrome.* deps)
    ├── background.js        # service worker: due checks + notifications
    └── icons/               # icon16/48/128.png (black + gold)
```

## Next build step

**Phase 1b — publish.** A content script that opens instagram.com's create
flow and fills in the caption and media for a due queue item, with manual
confirmation before anything goes live. Test only on a throwaway account.
