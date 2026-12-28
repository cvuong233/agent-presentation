# Mates Last War VN — Lineup System

## Overview
Automated lineup management for clan **Mates** in Last War VN.

## 🌐 Live Lineup Page
Moved off GitHub Pages — the page now lives in its own Vercel deployment
(see `lastwar-line-up-web/` in the LastWar project). This folder
(`agent-presentation/lastwar/`) is data-only now.

## Architecture
- **`players.json`** — single source of truth: ranks, battle history, and upcoming lineup state. Still lives here.
- **`lineup.html`** — no longer hosted in this repo. The frontend (`lastwar-line-up-web`) reads/writes this data through `lastwar-lineup-be` (a small backend on Railway), which holds the GitHub token and commits here via the Contents API. The frontend also has a direct-from-this-repo fallback read path (`raw.githubusercontent.com`) if that backend is ever down.
- To update: same as before for the data (edit `players.json` → push), but the page itself no longer needs a push/redeploy when only data changes.

## Battles
| Battle | Slot A | Slot B | Main | Subs | Reg Opens | Reg Closes |
|---|---|---|---|---|---|---|
| 🏜️ Bão Sa Mạc (SM) | Fri 18:30 ICT | Sat 08:30 ICT | 20 | 10 | Mon 9am | Thu 9am |
| ⛰️ Bão Hẻm Núi (HN) | Thu 21:30 ICT | Fri 08:30 ICT | 20 | 10 | Sat 9am | Tue 9am |

**Lineup is locked after registration closes.** Once a battle's registration has closed (HN Tue 9am, SM Thu 9am), don't change that battle's lineup. This covers new registrations, renames, bans and rank changes: update the player records, but leave the lineup until the result is processed and the lineup resets. Only change a locked lineup if the user explicitly asks.

## Official Data Model
- **`next_lineup`** = editable upcoming lineup
- Each `next_lineup.[sm|hn].[A|B]` contains only:
  - `main[]`
  - `subs[]`
  - `dayoff[]`
  - HN only, optional: `faction` + `faction_date` (see [Strategy map](#strategy-map))
- Top-level **`recent_removed[]`** = players recently removed from lineup; show once, then clear next lineup cycle
- **`players[name].yc_sm`** / **`players[name].yc_hn`** = yellow card count for that battle type (`0`, `1`, or `2`). See [Yellow Card (YC) Rules](#yellow-card-yc-rules).
- Remove old concepts from active use:
  - no `off[]`
  - no permanent `removed[]` display list for lineup rendering
  - no slot assignment logic (`sm_team` / `hn_team`) driving lineup rebuilds
  - no `cm` (consecutive miss) tracking — replaced entirely by `yc_sm` / `yc_hn`
- **`last_matches`** is kept as the record of who actually played. It is the *only* evidence used to decide YC resets and YC increments — a name in `last_matches.[sm|hn].[A|B].scores` means that player played.

## Strategy map
The lineup page builds each task force's battlefield plan itself from `main[]`, ranking players by
their stored first-squad `power` (players with no power are treated as strongest and flagged). Nothing
about individual positions is stored here.

- **SM:** the plan appears automatically once SM registration closes (Thu 9am). No data needed.
- **HN:** the plan appears only once that slot's side is confirmed. Set it on
  `next_lineup.hn.[A|B]`:
  - `"faction": "dawn"` (Dawnbreakers, two alliances) or `"rule"` (Rulebringers, one alliance)
  - `"faction_date": "<that slot's date>"` — must equal the slot's `date`; a mismatched (stale) side is ignored
- Setting `faction` is **not** a lineup change, so it's allowed after the lineup locks.
- A scheduled task asks the user for both sides every Tuesday after HN registration closes.

## Official Lineup Rules
- **Main capacity:** 20
- **Sub capacity:** 10
- **Selection order:** by squad power descending — stronger players in main, weaker in subs
- **Same power:** whoever registered first goes first (earlier comment time wins the higher spot)
- **Registration:** players register fresh each week with their current main squad power
- **Incomplete registrations don't count:** a comment must state both the **team (A/B)** and the **first squad power**. If either is missing (e.g. `55 air` with no team, or `Team A` with no power), the player is **not registered** — don't guess or fill it in.
- **Registering on someone else's behalf is allowed** (e.g. `đăng ký cho Bạch Long Mã bay 60M team B`), as long as it names the player, team and power.
- **Flexible registrations (`A or B`) count.** Place the player in whichever team lets the most registered players qualify (main + subs, 30 per team). When both teams are full, pick the team where the player bumped out to `waiting` has the lowest power. Mark the entry `"flex": true` so they can be moved later if it frees a slot.
- **Unknown names:** if a new name has the **same avatar** as an existing roster player, it's a rename: merge it under the new name straight away, without asking, and tell the user in the report. Otherwise add it as a new R3 member.
- **Always flag assumed renames.** Any time a player is treated as someone else under a new name (same avatar, result screenshots, or any other reasoning), list it explicitly in the reply as `old name → new name` with the reason, so the user can correct it. Never merge or count a rename silently.
- **Always show the latest in-game name.** When a rename is confirmed, merge the old entry into the new name everywhere in `players.json` (roster, ranks, lineups, last match scores) and keep the old entry's yellow cards, bans and notes. Spell names exactly as they appear in the latest screenshot.
- **Other alliance tags = not our member.** A player posting with a tag other than `[M8z]` (e.g. `[SXM]`) is not registered, and if they were on our roster they've left: remove them.
- **Indefinite bans.** A player with `players[name].banned: true` cannot register for SM or HN until the user lifts it (then delete `banned` and the note). Ignore their registrations.
- **Subs only.** `players[name].force_sub: true` means the player's registrations (SM and HN) always go to `subs[]`, never `main[]`, whatever their power, until the user lifts it (then delete the field and the note). It's not a yellow card: playing doesn't clear it, and missing from subs doesn't give a card unless they entered at `yc = 1`.
- **Timed subs only.** `players[name].force_sub_until` (a Saturday date) works like `force_sub` but only for battles on or before that date (`force_sub_sm_until` / `force_sub_hn_until` limit it to one battle type): their registrations go to `subs[]`. After that date, delete the field and the note.
- **Timed manual bans.** `players[name].ban_sm_until` / `ban_hn_until` (a Saturday date) bans a player from that battle type until that Saturday, set by the user directly (not a yellow card). Ignore their registrations for that type and don't re-insert them in the reset while the ban is active. Playing a battle does not clear it, and their `yc` count is untouched. When the date has passed, delete the field and the note.
- **Only current clan members count:** registrations from players not in `players` (left the clan, or other alliance tags like `[SXM]`, `[AppA]`) are ignored.
- **No cm rule, no score-based selection** — these are abolished. The **YC rule is live** — see below.
- **Dayoff:** player misses the upcoming match but is expected back the following cycle
- After each week's registration window, lineups are sorted by power and locked in as **manually edited state**

## Yellow Card (YC) Rules

Attendance penalty system. Tracked **per player, per battle type** in `players[name].yc_sm` and
`players[name].yc_hn`. Values are only ever `0`, `1`, or `2`.

### The transitions

Only these things ever change a YC count. After every battle:

| # | Situation | Effect |
|---|---|---|
| 1 | **Registered (main or subs) and PLAYED** — name appears in that battle's `scores` (from main **or** from subs) | `yc = 0` |
| 2 | **Registered in `main[]` and DID NOT play** | `yc += 1` |
| 3 | **Registered in `subs[]`, entered the battle already at `yc = 1` (i.e. sitting in subs *because* of that warning), and DID NOT play** | `yc += 1` → `2`, banned |
| 4 | **Registered in `subs[]`, entered the battle at `yc = 0` (sitting in subs for any other reason — bumped by power, chose to register there, etc.), and DID NOT play** | no change — no card |
| 5 | Ban expires (the following Saturday) | `yc = 0` |

The distinction between rules 3 and 4 is **why** the player was in subs, not just that they were in
subs. A miss only ever counts against a player who was either in `main[]`, or in `subs[]` as a
standing penalty from a prior main-slot miss. A player who lands in subs for an unrelated reason
(too weak to hold a main slot that week, voluntary sub registration, etc.) is held to no attendance
bar at all — missing costs them nothing, because `subs[]` isn't a demotion for them, it's just where
they registered. Playing, however, always resets the count regardless of which pool the player
played from (rule 1) — that part is unconditional.

Consequences of the resulting value:

| Value | Meaning | Lineup effect for the next battle of that type |
|---|---|---|
| `0` | Clean | Normal eligible pool — main or subs by power, as usual |
| `1` | One warning | **Forced into `subs[]`** as penalty. Still registered, still eligible to play. **Exception: R4/R5 keep their main slot** — the card is still recorded, but R4/R5 are never banned. |
| `2` | Second warning | **BANNED for 1 week** from that battle type. Removed from `main[]`, `subs[]`, and waiting list. Ban expires the following **Saturday**; they may re-register the week after, starting at `yc = 0`. **Exception: R4/R5 are never banned** — their count stays at `1` (cap), they keep their fixed main slot. |

### The rule that keeps getting broken

> **Playing resets the count to 0 — immediately, at that battle, unconditionally.**
> Playing **from subs** counts as playing. There is no such thing as carrying a YC through
> a battle the player showed up for.

Therefore a ban is only ever legitimate when the player's **two misses were consecutive** —
i.e. they went into the battle *already holding* `yc = 1` and missed again. Reaching `yc = 2`
by adding up two misses that had a played battle between them is **always wrong**.

### Worked examples

**Example A — reset (NOT a ban).** This is the case that was previously handled incorrectly.

| Week | State going in | What happened | Result |
|---|---|---|---|
| 1 | `yc_hn = 0`, in main | Did not play | `yc_hn = 1` → forced to subs next week |
| 2 | `yc_hn = 1`, in subs | **Played from subs** | **`yc_hn = 0`** → back to normal pool |
| 3 | `yc_hn = 0`, in main | Did not play | `yc_hn = 1` → forced to subs next week |

After week 3 the player has **one** yellow card and sits in subs. They are **not** banned.
The old bug was carrying week 1's card past the week-2 appearance and incrementing `1 → 2`.

**Example B — ban (correct).**

| Week | State going in | What happened | Result |
|---|---|---|---|
| 1 | `yc_hn = 0`, in main | Did not play | `yc_hn = 1` → forced to subs next week |
| 2 | `yc_hn = 1`, in subs | Did not play **again** | **`yc_hn = 2`** → banned from HN for 1 week |

Two misses back to back, nothing in between. Banned: removed from HN main, subs, and waiting;
`note` records the ban and its expiry Saturday. SM is untouched — their `yc_sm` is a separate count.

### Edge cases

- **Per battle type, independently.** Playing SM does **not** reset `yc_hn`, and vice versa. Only a
  battle of the same type resets that type's count.
- **Missing from subs is usually NOT a miss — check why they're there first.** A registered sub who
  doesn't appear in `scores` takes a card **only if** they entered the battle at `yc = 1` (i.e. they
  were sitting in subs as the penalty from a previous main miss). A sub who entered at `yc = 0` —
  too weak for a main slot that week, or registered as a sub by choice — keeps their count exactly
  as it was: no card, no reset. Example: `Bin 37` bumped to subs by power with `yc_sm = 0`, then
  misses a battle → `yc_sm` stays `0`. `Chivas2026` forced to subs with `yc_sm = 1` after missing
  main, then misses again from subs → `yc_sm = 2`, banned. Same pool, same absence, different
  outcome — the `yc` value entering the battle is what decides it. (Rule 1 still applies to any sub
  who *did* play: that resets their count to `0` regardless of why they were there.)
- **Dayoff is not a miss.** A player in `dayoff[]` was not registered for that battle: no card, and
  no reset either — their count is left exactly as it was.
- **Not registered at all → nothing happens.** YC only applies to players who were in `main[]` or `subs[]`.
- **Waivers.** Game errors / server issues affecting a whole slot, and players carrying an explicit
  waiver note (e.g. `Haizzzzzzzzzzzz`: `"- YC rules waived"`), do not take cards.
- **A revert is a reset.** If a player is later confirmed to have played (wrong IGN, missed in the
  screenshot), set the count to `0` — do not just decrement it.

### Processing order after a battle

1. Read that battle's `scores` from `last_matches`.
2. For every registered name (main or subs) who appears in `scores`, reset `yc = 0` — **resets
   first, before any increment is considered**, so no stale card survives a battle the player
   appeared in.
3. For every remaining name registered in `main[]` who does **not** appear in `scores`, increment
   `yc += 1`.
4. For every remaining name registered in `subs[]` who does **not** appear in `scores`: increment
   `yc += 1` **only if their `yc` going into this battle was already `1`**. If it was `0`, leave it
   at `0` — a power-bumped or voluntary sub owes no attendance.
5. Clear any ban whose expiry Saturday has passed (`yc = 0`, drop the `note`).
6. Only now, apply the lineup effects: `yc = 1` → subs (except R4/R5, who stay in main), `yc = 2` → removed from all pools. R4/R5 never reach `yc = 2`: a second consecutive miss leaves them at `yc = 1`, no ban.
7. Reset that slot's lineup for the next cycle — see [Lineup Reset](#lineup-reset).

## Fixed Players
- **All R4/R5 are fixed players.** When someone is promoted to R4, set `players[name].fixed` to their usual team in the same edit.
- **Fixed Team A (auto-registered every week):** Lerxinhiu, LinLin, zdevils, cường khùng, Rymi68, PTKhang RiO, Chỉ huy 21xyz1421, ʚɞ FOBIYA ʚɞ, ZzBMT47zz, Deptraitube2012 (R3, fixed by Cuong 2026-12-28)
- **Fixed Team B (auto-registered every week):** Hải Anh 0612
- At the start of each registration period, fixed players are automatically inserted into their team using their last stored power (`players[name].power` in `players.json`). They don't need to manually register.

## Ranks
- **R5:** Lerxinhiu
- **R4:** PTKhang RiO, Rymi68, cường khùng, LinLin, ʚɞ FOBIYA ʚɞ, Hải Anh 0612, Chỉ huy 21xyz1421, zdevils, ZzBMT47zz
- **R3:** everyone else (see players.json)
- **R2:** KhoaiiTây, Chua24, ChanzChanz, Bảo Anh 2011, HÀ NỘI, TrumNt
- **R1:** 洋芋片片 NCT2, 一程 ໃᘏᗢ Miu, 3  洽北北

## Files
| File | Purpose |
|---|---|
| `players.json` | All data: ranks, `last_matches`, `next_lineup`, player info. Source of truth. |
| `verification_checklist.md` | Checklist for making lineup changes / processing results |

`lineup.html` used to live here but was moved to `lastwar-line-up-web`
(separate Vercel deployment) to get instant cache invalidation on
deploy instead of GitHub Pages' CDN TTL. `lineup.py` referenced above
was already gone from this folder before this cleanup.

## Bot Behaviour
- **After lineup change:** bot replies with rank counts per affected slot only (e.g. `SM-B: R4:3 R3:14 R2:1 | Sub:2`)
- **Lineup URL:** only sent when user asks
- **Never:** send full lineup table unprompted

## Lineup Reset
There is **no cron**. A slot's lineup is reset **as part of processing that slot's battle result** —
recording the result and resetting are one operation, never two separate steps.

After a result for `[sm|hn].[A|B]` is recorded and YC is applied (see *Processing order* above):
1. Clear that slot's `main[]`, `subs[]`, `dayoff[]`, `waiting[]`.
2. Re-insert that slot's fixed players (`players[name].fixed`, per battle type if it's a dict) with their stored power.
3. Apply YC lineup effects: `yc = 1` → `subs[]` (R4/R5 stay in `main[]`), `yc = 2` → not inserted (banned).
4. Set the slot's `date` to next week's battle date.
5. HN only: delete `faction` and `faction_date` (next week's side is asked for again).

**Registration arrives before last week's result:** if a new week's registration must be entered while that battle type's result is still missing, copy the old slot lineups to `pending_results.[sm|hn].[A|B]` first, then reset and register. When the result arrives, apply YC against `pending_results` (not the new lineup), then delete it.

## Official Workflow
1. When a battle result comes in, the bot records it, applies YC, and resets that slot's lineup (see *Lineup Reset*)
2. Players text in: name, battle, team, and their current first squad power
3. Bot adds each player to `next_lineup` with their power value
4. Bot reports main/sub slot for each addition — and flags any changes (e.g. a player bumped from main to sub as stronger players register)
5. Push to GitHub → page updates automatically

## Player Management
- **Move to main:** edit `next_lineup.[mode].[slot].main`
- **Move to sub:** edit `next_lineup.[mode].[slot].subs`
- **Set dayoff:** move player into `next_lineup.[mode].[slot].dayoff`
- **Return from dayoff:** put player back into main/subs in the next cycle
- **Remove from lineup:** remove from `next_lineup` and add to `recent_removed[]`
- **Player leaves clan:** remove from roster and add to `recent_removed[]`
- **Change rank:** update `players.[name].rank` + `ranks` lists

## GitHub
Repo: https://github.com/cvuong233/agent-presentation
Push account: mie-vuong (admin collaborator)
Token: stored in ~/.git-credentials (admin, all cvuong233 repos)
