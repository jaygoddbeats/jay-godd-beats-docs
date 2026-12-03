# InstaDesk Autopilot — Design Doc (Phase 3)

**Status:** Dry-run / simulation only (Nov 28, 2026) — v0.3.0 adds Auto Target Niche, v0.4.0 adds Safe Unfollow (dry-run), v0.5.0 reworks autopilot to the visit model (likes only, up to 1,000/day)
**Engine:** `extension/autopilot.js` — pure JS, no chrome.* dependencies, unit-tested
(`tests/autopilot.test.js`, 21 tests, and `tests/niche.test.js`, 17 tests — all passing)
**Unfollow engine:** `extension/unfollow.js` — pure JS, no chrome.* dependencies, unit-tested
(`tests/unfollow.test.js`, 23 tests — all passing)
**UI:** Autopilot section in the popup (`popup.html` / `popup.js`)

> **The one thing to remember:** this build SIMULATES autopilot. It plans
> engagement actions and shows exactly what it *would* do. It does not follow,
> like, or view anything on any real Instagram account. There is no live
> execution path in the extension yet, and building one is a separate,
> separately reviewed decision.

---

## 1. What "autopilot" means here

Matching the original program's autopilot: the extension visits one
account at a time in the account's niche, likes 2–4 of that account's
pictures, and only then moves on to the next account — so a share of
them follow back. It runs on a schedule, inside strict safety limits,
instead of the creator doing it by hand for an hour a day.

Autopilot is **growth assistance, not growth hacking**. It never pretends to
be the user in conversation.

## 2. Targeting

The user tells autopilot where to look. Nothing is scraped from Instagram by
the extension — in the dry-run the candidate pool is simulated; in a future
live version the same targeting inputs would drive in-page discovery through
the user's own session.

| Source | Input | Example |
|---|---|---|
| Hashtags | Up to 10, typed in the popup | `#trapbeats`, `#typebeats` |
| Competitor followers | Up to 10 usernames | producers in the same lane |
| Locations | Up to 10 place names | `Toronto`, `Brampton` |

**Realism filter.** Every candidate account gets a realism score (0–1) from
signals a human would check: has a profile picture (+0.35), has 10+ posts
(+0.35), follower/following ratio between 0.2 and 5 (+0.3). Only accounts
scoring **≥ 0.6** are ever engaged. Bots and empty shells are skipped, not
just because they're low value — engaging them is what gets accounts flagged.

**Skip rules.** On top of realism, an account is targeted only when it is
**not private** and the user does **not already follow it** — and it has at
least 2 pictures to like. The plan records how many accounts each rule
skipped, so the filter is visible, not assumed.

## 3. Actions — the visit model (v0.5.0)

A plan is a sequence of **account visits**. Each visit picks one account
and likes **2–4 of that account's pictures** (never more pictures than the
account has), then the planner moves on to the next account. All the likes
of one account are consecutive, in order — never scattered one-like-per-
account across many accounts — and an account is never visited twice in
one day. Every planned action carries its account, its visit number, and
its niche.

| Action | What it does | Risk |
|---|---|---|
| Like (2–4 per visit) | Like 2–4 recent pictures on one account, then move on | Medium — volume is the risk, see the warning below |

> **⚠ 1,000 actions a day is far above what Instagram normally tolerates.**
> That is the behaviour most likely to trigger an action block or a ban.
> The budget goes that high only because the original program works that
> way. If this ever runs live, start low on a throwaway account — never
> the main @therealjaygoddbeats account — and only raise the budget after
> days with zero warnings, blocks, or verification challenges (see §6).

### What autopilot deliberately does NOT do

- **No auto-comment.** Comments are where automation is most obvious and
  most likely to be reported as spam.
- **No auto-DM.** DMs pretend to be the user in conversation. Never automated.
- **No follows or story views in the visit model.** The original program's
  autopilot likes pictures — follows and story views are out for now.
- **No mass actions.** Every like is individually spaced and capped.
- **No unfollow churn.** Follow/unfollow cycles are a classic flag. Autopilot
  never unfollows anyone.
- **No engagement with your own followers' list as a target pool.** It looks
  outward, at the niche, not inward.
- **No private accounts, no accounts you already follow.** Both are skipped
  before planning (see §2).

## 4. Safety model

The model is: **act like a keen human, never like a script.** Every limit
below is enforced by the planner itself, not by goodwill — a plan that would
break a limit is never generated.

| Limit | Default | Why |
|---|---|---|
| Daily action budget (master cap) | 1,000/day (user-settable 50–1,000) | Binds everything; no day can exceed it. See the 1,000/day warning in §3 — this high because the original program works that way, not because it is safe. |
| Likes per visit | 2–4 per account | The original program's pattern — visit, like a few pictures, move on |
| Delay between likes (same account) | Random 5–15s | Quick, like a human browsing one profile |
| Pause between accounts | Random 30–120s | The "moving on" gap — longer than the within-visit gaps |
| Session length | Max 80 likes, then rest | Humans take breaks; scripts don't |
| Rest between sessions | Random 10–20 min | |
| Night window | No actions 00:00–07:00 | Nobody engages at 3am |
| Day end | No actions after 23:00 | |
| Toggle | OFF by default | Nothing runs — or is even planned — until the user arms it |
| Kill switch | One click, immediate | Clears the whole planned queue, forces the toggle OFF |

**Kill switch semantics.** It is not a "pause". It cancels the plan
(status `cancelled`), empties the action list, zeroes the stats, and turns
the toggle off. Re-arming requires the user to deliberately toggle on and
run a new dry-run.

**What the planner does when a limit would bind.** It stops planning more
actions rather than bending a rule — a plan can come out smaller than the
budget (e.g. late in the day), never bigger.

## 5. How the dry-run works (what's built now)

1. User opens the popup → Autopilot section.
2. User turns autopilot **ON** (default OFF), enters hashtags, sets a daily
   budget (default 1,000 — see the warning next to the setting).
3. User clicks **Run dry-run**.
4. The engine (`generatePlan`) builds a simulated candidate pool from the
   targeting inputs, drops private accounts, accounts the user already
   follows, accounts with too few pictures, and unrealistic accounts, then
   plans a day of account visits — 2–4 likes per account, 5–15s apart
   inside a visit, 30–120s between accounts, rest breaks between sessions,
   nothing in the night window.
5. The plan is stored in `chrome.storage.local` under
   `instaDeskAutopilotPlan` and shown in the popup as a dry-run log,
   grouped by visit: time, visit number, how many pictures, simulated
   target, source hashtag, and niche. Every line is labelled "would" —
   e.g. *"14:32 — Visit 3 — Would like 3 pictures on @prodby_kai23
   (via #trapbeats · niche: Trap)"*.
6. Nothing is executed. The log is the whole output.

**Try it:** turn autopilot on, keep the default 1,000-action budget, hit
**Run dry-run**. Then hit **Kill switch** and watch the plan disappear and
the toggle flip off.

## 6. What a future live version would need

Live execution is **out of scope for this build** and must not be attempted
by flipping a flag — the code path does not exist. When (and if) it is built,
it needs all of this first:

1. **Throwaway-account testing only.** Never the main account
   (@therealjaygoddbeats). A fresh account with no audience to lose, run for
   at least 2 weeks before any decision.
2. **Gradual ramp-up.** Start at the minimum budget (50 actions/day) for a
   week. Only raise the budget if there are zero warnings, action blocks,
   or verification challenges. Never jump straight to the 1,000 cap.
3. **Human-in-the-loop confirmation.** The first live builds should show
   each planned action and require a tap to execute it — autopilot proposes,
   the human approves.
4. **Action-block detection.** If Instagram returns a block or a
   "try again later", the engine must stop for 24–48 hours automatically
   and tell the user, not retry.
5. **Separate review.** The live execution module gets its own code review
   and its own warning screen before it ships, because it is the single
   riskiest thing this extension can do.
6. **Honest store listing.** Chrome Web Store review scrutinizes automation
   hard. The listing must describe exactly what the tool does, and the
   autopilot module may need to ship as a separate, clearly labelled add-on.

## 7. Auto target niche (v0.3.0)

Before v0.3.0, autopilot only targeted hashtags the user typed by hand.
Auto target niche means the user can just turn autopilot on and it knows
who to target. It resolves in three layers, in this priority order:

**1. Manual override (always wins).** If the user types hashtags in the
manual field, those are the pool — auto niche is skipped entirely.
Niche is labelled `Manual` in the plan and log.

**2. Auto-detect from recent captions.** With **Auto target niche** on
(default), the engine scores the user's recent captions against weighted
keyword sets for each genre (a term counts when it starts a word, so
`#trapbeats` counts for "trap" and "trapbeats"). The highest-scoring
genre wins — but only if it scores at least 3 and beats the runner-up.
The popup shows the result with its reason, e.g.
*"Detected: Trap — 4 of your last 6 captions"*. The captions are a small
editable list in the popup (one per line, prefilled with samples); the
extension reads no live Instagram data — detection runs on what the user
pastes in.

**3. Genre preset (fallback).** When detection is unsure — no captions at
all, no strong signal, or a tie for first place — it falls back to the
preset the user picked (default: Trap). The preset is also what runs when
auto-detect is turned off. Each preset is a full targeting lane:

| Preset | Hashtag pool | Archetypes (simulated sources) |
|---|---|---|
| Trap | #trapbeats, #trapbeat, #hardtrapbeat, #trap, #darktrap, #trapproducer, #traptypebeat, #trapbeatsforsale, #808beats, #trapvibes | trap producer, type beat maker, 808 producer |
| Hip-Hop | #hiphopbeats, #hiphop, #rapbeats, #typebeat, #beatsforsale, #rap, #hiphopproducer, #rapper, #hiphopmusic, #newhiphop | hip-hop producer, rap beat maker, boom bap producer |
| R&B | #rnbbeats, #rnb, #rnbmusic, #rnbsinger, #rnbsoul, #slowjams, #rnbbeat, #singersongwriter, #rnbsongs, #vocalist | r&b producer, soul singer, vocalist |
| Dancehall | #dancehall, #dancehallmusic, #dancehallbeats, #jamaica, #reggae, #dancehallartist, #dancehallvibes, #dancehallriddim, #caribbean, #dancehallqueen | dancehall artist, reggae producer, caribbean singer |
| Club | #clubbeats, #clubtrap, #clubmusic, #club, #partymusic, #clubbanger, #clubanthem, #dj, #nightlife, #trapmusic | club dj, party promoter, edm producer |
| Drill | #drillbeats, #drill, #ukdrill, #nydrill, #drillmusic, #drilltypebeat, #drillproducer, #drillrapper, #drillbeat, #drillscene | drill producer, drill rapper, uk drill artist |

**How it plugs into the planner.** The resolved niche supplies the
hashtag pool (and preset archetypes) the simulation engine builds its
candidate pool from. The plan records `niche`, `nicheSource`
(`manual` / `detected` / `preset`) and `nicheReason`, and every planned
action carries the niche — the dry-run log reads e.g.
*"14:32 — Visit 3 — Would like 3 pictures on @prodby_kai23
(via #trapbeats · niche: Trap)"*.

**Switching niche re-plans.** Changing the auto toggle, the preset, the
captions, or the manual hashtags re-runs the dry-run automatically when
a plan is on screen, so the log always matches the niche shown.

**Safety is unchanged.** Auto niche only chooses *who* to target — it
cannot raise a cap, shorten a delay, or execute anything. All 21 autopilot
tests still pass, plus 17 niche tests (`tests/niche.test.js`):
detection picks Trap / R&B / Dancehall / Drill from matching captions,
falls back on empty / tied / weak captions, manual override wins, preset
wins when auto is off, and plans still respect every cap — with the visit
model (2–4 likes per account, grouped, private and already-followed
accounts skipped).

## 8. Safe unfollow non-followers (dry-run, v0.4.0)

Mass unfollowing is one of the fastest ways to get an Instagram account
action-blocked, so this feature is built around restraint: it finds
accounts you follow who don't follow you back, and only ever *plans*
unfollows — slowly, in small batches, after you approve each account by
hand. Autopilot itself still never unfollows anyone (§3); the cleanup is
a separate, user-reviewed flow that shares the same dry-run rules.

**What it is:** a "Clean up follows" section in the popup. It scans a
SIMULATED following list (generated placeholder accounts, not your real
data) and flags who is safe to consider unfollowing.

**Who gets flagged.** An account is flagged only when ALL of these hold:

| Rule | Why |
|---|---|
| Doesn't follow you back | The whole point — mutuals are never listed |
| Not on the keep list | Collaborators and friends belong on the keep list; anyone on it never appears in the results. The list starts empty — add the people you want to keep. |
| Followed at least 14 days ago | Grace period — nobody you just followed gets flagged |
| No recent DM conversation | If you've talked recently, the relationship is live |
| Not verified (default) | Verified accounts are kept unless you turn that setting off |

Each flagged account shows its reason in plain words, e.g.
*"doesn't follow you back · followed 60 days ago"*. The flagged list is
sorted oldest-followed first — the safest to review first.

**Review before anything.** Nothing is queued until the user ticks the
checkboxes and hits **Approve selected**. Unapproved accounts are never
queued, and ticking is per-account — there is no "approve everything"
button (there is a Select all / Clear helper for convenience, but
approval is still an explicit tap on Approve selected).

**Batch safety limits (enforced by the planner, not by goodwill):**

| Limit | Default | Why |
|---|---|---|
| Daily cap | 20/day (user-settable 5–30) | Small batches are the whole point |
| Spacing | Random 3–10 minutes between unfollows | Human-like pacing; never a burst |
| Window | Only 08:00–22:00 local | No late-night automation |
| Batches | Max 1 per day | A second batch the same day is refused |
| Kill switch | One click, immediate | The autopilot kill switch also clears any approved unfollow queue |

**What the planner does when a limit would bind.** It stops planning
rather than bending a rule — a batch can come out smaller than the
approved list, with the rest deferred (named in the plan, to approve
again tomorrow). Approvals that are no longer flagged (e.g. the keep
list changed since the scan) are dropped from the plan.

**Try it:** open the popup → Clean up follows → set the daily cap
(default 20) → **Run scan (dry-run)** → tick the accounts you approve
→ **Approve selected** → read the planned batch ("Would unfollow @user
· +6 min"). Hit the autopilot **Kill switch** and watch the queue clear.

**What a future live version would need.** Same bar as §6 (throwaway
account first, gradual ramp-up, human-in-the-loop, action-block
detection, separate review) — plus, for this feature specifically, the
live scan must read the real follower/following lists through the
user's own session, and the first live runs should start at the
minimum cap (5/day) for at least a week. Live unfollow is out of
scope for this build: the code path does not exist.

## 9. Files

| File | What it is |
|---|---|
| `extension/autopilot.js` | Simulation engine: settings validation, niche detection + presets, candidate generation, eligibility filter (realism / private / already-followed / too few posts), visit-model plan scheduler, kill switch. No chrome.* calls — testable in plain Node. |
| `extension/unfollow.js` | Safe-unfollow simulation engine: settings validation, simulated following list, scan filters (mutuals / keep list / grace period / recent DMs / verified), batch planner with caps, kill switch. No chrome.* calls — testable in plain Node. |
| `tests/autopilot.test.js` | 21 tests, run with `node tests/autopilot.test.js`. Proves budget cap (50 / 200 / 1000), visit grouping (2–4 likes, consecutive), private and already-followed accounts never targeted, delays (5–15s in-visit, 30–120s between accounts), sessions, night window, kill switch, toggle-off refusal, determinism. |
| `tests/niche.test.js` | 17 tests, run with `node tests/niche.test.js`. Proves detection, fallback, manual override, preset use, niche on plans, caps with auto niche on, visit grouping with auto niche on. |
| `tests/unfollow.test.js` | 23 tests, run with `node tests/unfollow.test.js`. Proves mutuals / keep list / grace period / recent DMs / verified are never flagged, daily cap, 08:00–22:00 window, 3–10 min spacing, one batch per day, approval-only queueing, kill switch. |
| `extension/popup.html` / `popup.js` / `popup.css` | Autopilot section: toggle, auto target niche toggle + detected-niche display, preset picker, editable captions list, manual hashtags, budget (50–1,000) with the 1,000/day warning, dry-run button, kill switch, dry-run log grouped by visit. Clean up follows section: daily cap, keep-verified toggle, keep-list manager, scan button, review list with checkboxes, approve-selected button, approved batch view. |
| `AUTOPILOT.md` | This file. |
| `SPEC.md` §2 (Phase 3) | Roadmap view of the same feature. |
