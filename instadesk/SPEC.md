# InstaDesk — Product Spec (working title)

**Status:** Phase 1 prototype + Autopilot dry-run (Nov 28, 2026) — v0.2.0
**Owner:** Jay Godd Beats
**What this is:** A Chrome extension (Manifest V3) that turns instagram.com into a full
desktop client for creators — post, schedule, download, track, and grow — modelled
on the INSSIST feature set, built from scratch. Nothing in this project copies
INSSIST code; its open-source MCP server (github.com/inssist/mcp) was used as
reference for ideas only.

---

## 1. What the app does

Creators manage Instagram from a desktop browser instead of a phone:

- **Post from PC/Mac** — publish posts, reels, stories, and carousels from the
  browser, with captions, hashtags, and media picked from local files.
- **Schedule** — queue content for a date/time; the extension reminds you when
  an item is due and (later) publishes it for you.
- **Download** — save videos, photos, stories, and highlights to your computer.
- **Audience health** — see who unfollowed you, spot bots/spam followers, keep
  the account clean.
- **Growth autopilot** — automated engagement (likes/follows/DMs) that finds and
  engages real users and converts them into followers.

The extension works inside the user's own logged-in instagram.com session. It
never asks for the Instagram password, never stores credentials, and never
proxies the account through a third-party server. All user data stays on the
user's computer (chrome.storage.local) unless they opt into cloud sync later.

## 2. Feature list by phase

### Phase 1 — Post + schedule from desktop (current build)
- Compose a post: caption, hashtags, media picker, post type
  (post / reel / story / carousel).
- Scheduled-posts queue stored in `chrome.storage.local`.
- Background service worker checks the queue on a timer and flags due items
  with a browser notification.
- Popup UI shows the queue, lets you edit/delete items, and marks items due.
- **Not yet in Phase 1:** actual publishing to Instagram (the queue is the
  foundation; publish-time upload comes next — see §6).

### Phase 2 — Downloads, unfollower tracking, bot detection
- Download videos, photos, stories, highlights from any account you follow.
- Follower snapshots: record your follower/following lists on a schedule and
  diff them to show who unfollowed / who doesn't follow back.
- Bot/spam detection: flag accounts with bot-like signals (no profile pic,
  near-zero posts, extreme follow/follower ratio, spammy bio patterns).
- Story viewer: view stories from the desktop client.

### Phase 3 — Growth autopilot (dry-run built; live NOT built)
- **Built now (v0.5.0):** a dry-run simulation engine (`extension/autopilot.js`)
  + Autopilot section in the popup. The user sets target hashtags, a daily
  action budget (50–1,000, default 1,000), and toggles autopilot on (default
  OFF); **Run dry-run** generates a day of account visits — 2–4 likes per
  account, then on to the next account, skipping private accounts and
  accounts the user already follows — inside hard caps, and shows them as a
  "would" log grouped by visit. A kill switch cancels the plan and forces
  the toggle off. All targets are simulated placeholder accounts — no real
  Instagram data is read and no live action is executed. **Warning: 1,000
  actions a day is far above what Instagram normally tolerates and is the
  behaviour most likely to trigger an action block or a ban** — the budget
  goes that high only because the original program works that way; any
  future live test starts low on a throwaway account, never the main one.
  Full design, safety model, and live-test plan: [AUTOPILOT.md](AUTOPILOT.md).
  Engine tests: `node tests/autopilot.test.js` (21 tests).
- Automated engagement: like, follow, and comment on posts from target
  hashtags/accounts, with daily limits and randomized timing.
- Auto-DM to new followers (opt-in, templated).
- Analytics dashboard: follower growth, best posting times, top posts.
- This phase carries the highest account risk — see §4. **Live execution is
  deliberately not built yet** and needs throwaway-account testing, gradual
  ramp-up, human-in-the-loop confirmation, and action-block detection first
  (AUTOPILOT.md §6). Auto-comment and auto-DM are excluded from the design
  entirely.

## 3. Tech stack

| Layer | Choice | Why |
|---|---|---|
| Platform | Chrome extension, Manifest V3 | The only way to run inside instagram.com; MV3 is what Chrome Web Store requires |
| Language | Vanilla JavaScript (no framework) | Small surface, fast review, no build step for v0.1; framework can come later |
| UI | Popup HTML/CSS, content scripts on instagram.com | Popup for composing/queue; content script for in-page actions (Phase 1b+) |
| Storage | `chrome.storage.local` first | Private by default; cloud sync is a later, opt-in decision |
| Scheduling | `chrome.alarms` + service worker | MV3 service workers sleep; alarms wake them to check due items |
| Publishing | Content script driving instagram.com's own upload flow | Works through the user's own session, same requests the site makes when you click |
| Backend (later) | Optional; only for Pro sync/billing | Free tier works fully offline; Pro adds sync + license checks |
| Payments | Stripe or FastSpring (TBD) | Standard for extension Pro tiers |

**Repo layout**

```
inssist-like-app/
├── SPEC.md                  # this file
├── AUTOPILOT.md             # autopilot design: targeting, safety model, live-test plan
├── README.md                # how to load and use the prototype
├── tests/
│   └── autopilot.test.js    # 16 autopilot engine tests (node tests/autopilot.test.js)
└── extension/               # the loadable Chrome extension (MV3)
    ├── manifest.json
    ├── popup.html
    ├── popup.css
    ├── popup.js             # compose UI + queue logic + autopilot UI
    ├── autopilot.js         # dry-run simulation engine (no chrome.* deps)
    ├── background.js        # service worker: due-item checks + notifications
    └── icons/               # icon16/48/128.png (black + gold)
```

## 4. Honest risks

Read this before investing real time or money:

1. **Instagram / Meta terms.** Instagram's Terms of Use prohibit automated
   access and scraping. INSSIST survives by working through the user's own
   browser session (same requests the site makes), but Meta can change the site
   at any time and break the extension, or flag accounts that behave
   robotically. There is no official public API for posting reels/stories,
   scheduling, downloading, or follower diffing — everything here is
   unofficial.
2. **Account-flag risk, especially autopilot growth.** Automated likes/follows/
   DMs are the #1 trigger for action blocks, temporary locks, and shadowbans.
   Phase 3 must ship with conservative daily limits, human-like randomized
   timing, and a big warning screen. A creator's main account (like
   @therealjaygoddbeats) should never be the test account — use a throwaway
   account for testing.
3. **No official API for most of this.** Meta's Instagram Graph API covers
   business accounts for basic publishing and insights, but not stories,
   downloads, unfollower tracking, or engagement automation. Expect breakage
   whenever Instagram ships a redesign.
4. **Chrome Web Store review.** Extensions that automate another site face
   extra scrutiny; the listing must be honest about what it does, request only
   the permissions it needs, and pass review. "Growth autopilot" wording is a
   red flag in review — Phase 3 may need to ship as a separate, clearly
   labelled module.
5. **Security posture.** The extension runs with access to instagram.com.
   Keep permissions minimal (storage, alarms, notifications + the instagram.com
   host), never collect passwords, never send data to a server the user didn't
   opt into, and publish a privacy policy before any public release.
6. **Cloning risk.** Building "like INSSIST" is fine; copying its code,
   branding, or assets is not. All code here is original.

## 5. Monetization sketch

| Tier | Price (sketch) | Includes |
|---|---|---|
| Free | $0 | Post from desktop, basic queue (e.g. 5 scheduled posts), downloads |
| Pro | ~$14.50/month (INSSIST's price point; user's was $22.04 CAD) | Unlimited scheduling, unfollower tracking, bot detection, story tools, priority support |
| Pro+ / Teams | TBD | Growth autopilot, analytics dashboard, multi-account |

- Free tier must be genuinely useful or nobody converts.
- Pro is a subscription (Stripe/FastSpring) with a 7-day trial.
- No ads, no selling user data — the product is the business.
- Price in USD for the store listing; CAD pricing follows the exchange rate
  at checkout (the user's INSSIST sub billed $22.04 CAD).

## 6. What the prototype proves (and what's next)

**Proves now (v0.1):** the extension loads unpacked, the compose UI works,
the queue persists in `chrome.storage.local`, and the service worker flags due
items with a notification.

**Next build steps, in order:**
1. **Phase 1b — publish:** content script that opens instagram.com's create
   flow and fills caption/media for a due queue item (manual confirm first,
   auto-publish later). Test on a throwaway account only.
2. **Phase 1c — recurring schedules + drafts:** repeat schedules (e.g. every
   Mon/Wed/Fri), draft posts, media thumbnails in the queue.
3. **Phase 2:** follower snapshots + unfollow diff (content script reading the
   followers list), downloader, bot heuristics.
4. **Phase 3 (live, later):** engagement execution with human-in-the-loop
   confirmation, action-block detection, and gradual ramp-up on a throwaway
   account — only after the dry-run is reviewed. See AUTOPILOT.md §6.
5. **Launch prep:** privacy policy, store listing copy, Pro billing, beta
   testers.
