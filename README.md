# nugget-review

Phone-first review dashboard for the [nugget pipeline]
(https://github.com/mikegarton/yt-nugget-pipeline) — YouTube channels and
Substack publications through one review loop. This repo is the **static
shell only**, served by GitHub Pages (public + Pages enabled 2026-07-29):

Layout since 2026-08-23: **one folder per installable app**, each with
its own `manifest.webmanifest` whose `scope` is that folder — Chrome
treats overlapping scopes as ONE app (an N-add installed with the old
whole-site scope made the viewer "already installed" and uninstallable
as its own app). Root `index.html` / `ops.html` / `capture.html` /
`share.html` are one-line redirects that carry the query string, so old
bookmarks and an old N-add's share action keep working.

- `view/index.html` — the viewer (filter, sort, rate abstracts, queue
  clips; under Scope = My adds it shows the manual adds that produced zero
  nuggets — you asked, so the answer is shown — at the low end of the list,
  each row with a "retire" button that stamps
  `yt_media.manual_empty_retired_at`; the count line names every
  non-default content filter, viewer-spec §17). Since 2026-09-30 it also
  feeds the tap log (viewer-spec §18): every tap carries the device's clock
  time and a random device id, and card opened/closed, page hidden/shown
  and Apply are sent as events of their own; an event that cannot be sent
  waits on the device and the count line ends "log: N unsent". The method
  for tuning the sift-time values worked out from that log is recorded in
  working_docs `studies\log-scale-two-humps-crossover-case-study.md`.
  Installable as **N-view** (`view/manifest.webmanifest`).
- `view/clips.html` — the clip player (2026-08-22): plays the queued
  nuggets as clips back-to-back in an embedded YouTube player — one tap,
  phone in the pocket, audio on earbuds. Same key as the viewer.
- `notes/index.html` — the cliff notes page (2026-12-01): the newest cliff
  note per video from yt-review's `GET /cliff-notes`, drawn by table-viewer v3
  (`table-viewer-core.js` + `table-viewer-v3.js`) as a table or a thumbnail
  grid. Verdict is the card frame's color, confidence its strength. A tap on a
  title or card opens the note beside its video (right half when the window is
  wider than tall and at least 900 px; over the list otherwise), every time in
  the note seeks the embedded player, and a section's time plays that section
  and pauses at its end. Same review key, in the `x-review-key` header.
  Installable as **N-notes** (`notes/manifest.webmanifest`).
- `ops/index.html` — a section page since 2026-09-22. Since 2026-10-31 the
  table-viewer module's version 2 draws the page around the tables
  (table-viewer spec draft 13, E1 and E14 to E17): a pinned top row of focus,
  the controls status between < and > (view, table, columns, filters, narrow,
  group, order, notes, wrapping around; every load starts at table; choosing a
  view or a table moves it one step forward), a count (columns at view and
  columns, rows at every other step, stacked) and Z− Z+; under it the step's
  row: the View list with save view and delete view in the bottom corners, the
  table chooser with the instructions, the column buttons, filters, bound boxes,
  group, order, or the table's notes by category. Focus shows controls, the
  table's name dragged sideways, the rows count and Z− Z+. The page hands the
  module one entry per table (Sift time's two tables are two entries) plus its
  own Pipeline parameters and Code constants, each with its notes, and sets
  `--tv-bottom-inset` while the player bar shows. Saved views (a table's filters,
  bounds, sort, columns and group kept under a name on this device; since
  2026-10-22) and the text size (sizes
  the whole page, remembered per device) are the module's too. One entry
  shows at a time (Limits & burn, a table-viewer instance
  since 2026-10-19, with pause/resume searches per campaign, campaign yield, sources, category tags, channel
  economics lifetime and by month, audio files, sift time (sittings, and time by source
  and campaign phrase, worked out from the tap log; since 2026-09-30),
  parameters, code constants). Under the Limits table one line says when
  the last campaign sheet sync arrived (since 2026-10-01), and a campaign row's
  button stops or starts the campaign (draft, active, stopped at both levels since
  2026-10-06). Audio files (since 2026-10-29) is one row per card, post or
  transcript in one voice with rendered audio (kind, name, files, MB, length
  measured or estimated, created, cost, queued by, played, voice; an item
  rendered in two voices has two rows): play starts a row, delete (armed, ops
  write key) removes the item's files in every voice, render rows, unplayed
  playlist entries and A mark, play in table order plays every row as the table
  shows them (the table-viewer handle's `shownRowsTblVwr()`), each in its own
  voice (the row's `vendor.model.voice` sent as `/tts-urls`' `voice`), and a
  player bar fixed to the foot of every section offers pause, next and stop,
  asking `/tts-urls` for each row as it starts and naming a row with no files
  as skipped. A campaign's row in Limits shows its resolved priority
  ("priority 2", from `priority_effective`, the view
  `yt_campaign_priority_effective`: item override, campaign, channel, source,
  then 3; a blank level is normal) in place of the campaign-level tier column. A channel is subscribed, not subscribed or blocked: its label
  carries the word, and block and unblock (armed, ops write key,
  `/channel-state`) sit beside subscribe and the unsub pair. Campaign yield
  shows the phrase's and the campaign's status words as the database holds
  them, and sources show enabled once. The metric tables are instances of the
  table-viewer module, loaded from
  its own Pages site, `https://mikegarton.github.io/table-viewer/table-viewer-v1.js`
  since 2026-09-24 and `table-viewer-v2.js` since 2026-10-31 (the copy in `ops/` was removed 2026-09-24):
  enum filters with All first, min/max bounds, Sort
  and Dir over every column, a column chooser, row folding instead of
  horizontal scroll, grouping, an action cell (subscribe, the unsub pair,
  block and unblock, play and delete, priority edit with the ops write key). Spec: working_docs
  `projects\table-viewer\table-viewer-spec.md`. Marked knobs in the
  parameters section stay editable with the ops write key; bounds enforced
  server-side, changes audited. Installable as **N-ops**
  (`ops/manifest.webmanifest`).
- The control room (`home.html`) moved to `C:\dev\control-room\` on
  2026-08-08 — it is a cross-project personal hub, not part of this app's
  shell. The paste box for sending YouTube links (`yt-add`) lives there.
- `extension/` — Chrome extension (MV3, load unpacked): Alt+Q sends the
  current tab's video to the pipeline; right-click any YouTube link for the
  context menu; badge counts today's adds. Endpoint + review key live in
  the extension's own storage, never in this repo.
- `capture/index.html` — user instructions for all four capture surfaces
  (extension install/use, the Android share sheet, the unlisted-playlist
  inbox that covers the NVIDIA Shield and phone/tablet YouTube apps, and
  the paste box), plus the on-site review-key save box (`#setup`) that the
  share handler depends on; it is also the **N-add** PWA `start_url`
- `capture/manifest.webmanifest` + `capture/share.html` + root `sw.js` —
  N-add: the installable PWA whose `share_target` puts "Nuggets" in
  Android's share sheet; YouTube app → Share → Nuggets posts the video to
  `yt-add` (share.html reads the review key saved by the setup box). The
  service worker (root, registered as `../sw.js` by every page) caches
  nothing — install-eligibility only. Only N-add carries the share_target
  (keeps the share sheet single). Icons: gold N = N-add, blue N+V = N-view,
  green N+O = N-ops.

It contains no data and no secrets: all data comes from the pipeline's
key-gated `yt-review` Supabase function (JSON, CORS-enabled). The key is
saved once per device in the capture page's setup box (`capture/#setup`)
and kept in the browser's localStorage (`cr_review_key`, shared by all
pages), so the installed apps open without a key in any start_url — the
public repo forbids one there. Every API call sends it in the
`x-review-key` header (the viewer's page-hidden beacon, which cannot set a
header, in the body of its /event request); it never goes in an address.
A page opened with an old `?key=` takes it out of the address and never
saves it, so an old bookmark cannot overwrite the device's key.

Why Pages: Supabase's gateway rewrites any `text/html` response from
`*.supabase.co` to `text/plain` with a sandbox CSP, so the shell cannot be
served next to the API.

Bookmark: `https://mikegarton.github.io/nugget-review/view/` (the old root
URL redirects there). Clips: `…/nugget-review/view/clips.html`;
ops: `…/nugget-review/ops/`; cliff notes: `…/nugget-review/notes/`; capture how-to: `…/nugget-review/capture/`.

## The review loop (2026-08-22)

Spec of record: `working_docs/projects/nugget-review/viewer-spec.md` draft 6
— every control documented desc / args / pre / modifies / post, written
before the code, plus the controls-by-state-variables matrix.

1. Filter and sort the abstracts, read them, rate them. Three independent
   star rows, one per reading depth (Mike, 2026-09-17; viewer-spec §15):
   header stars rate the title card (`yt_media.med_ai_hl_rating`),
   card-line stars rate the headline (`yt_nuggets.nug_ai_hl_rating`),
   expanded-card stars rate the abstract (`yt_nuggets.nug_ai_abstract_rating`,
   the only level that pickles, filters or sorts). Scale: 1 never gonna
   look · 2 unlikely to use · 3 didn't regret · 4 good · 5 outstanding.
   Tap the same star again to clear. Every star row is the last item of
   a right-justified strip, nearest the right thumb; an unselected star is
   a dim beige outline, a selected star solid gold (Mike, 2026-09-18;
   viewer-spec §16).
2. **1–2★ = pickled**: the card shows "pickled — hidden from the default
   view (kept; find it under Rating → Pickled)", then leaves the default
   view. Nothing is ever deleted (the old 1★ purge is retired); pickled
   rows are reachable only through the Rating dropdown's Pickled choice.
3. **A / V / R list buttons** (2026-08-23; on every nugget card, A/V on
   video headers as bulk controls): send a nugget to exactly one list —
   **A** audio (the clips page plays it hands-free), **V** video (the
   watch list; the add-only sync mirrors these videos onto your YouTube
   watch playlist), **R** reading (posts). The data-backed suggestion is
   pre-outlined (dashed green): posts → R; needs-viz ≥ `viz_hi` → V; ≤
   `viz_lo` → A; between/unscored → both. Tap the lit letter to clear;
   another letter moves it. The compact strip `A C B V` (appeal · coach ·
   broccoli ± · needs-viz) on each card is the data behind the choice.
4. **Watched marking is gone** (2026-08-20 ruling): no toggle, no filter,
   nothing reads `watched_at`.

## Controls (viewer-spec draft 6 §1–§3)

Three horizontally scrollable rows of dropdown chips, each chip with its
dimension label above it (the label scrolls with the chip); every filter
leads with **All** as its default; "Any" is retired. Choices persist in
`localStorage` (`ytr3`). Row order follows the layered rule: a control that
modifies another sits to its left; meaning-changers fill the no-scroll
zone; frequency orders the rest; utilities last.

- **Focus strip (viewer-spec §14, 2026-09-11)**: the **focus** button
  pinned at row 1's left collapses the three rows, the count line and the
  status line into one sticky row for read-and-rate sessions. The strip
  pins **controls** (back to the rows), the red Apply while a load is
  pending, and a mode button that cycles three subsets: *where* (the
  lowest-granularity selection, judgment filters as text, and position
  "n of L listed / A available", prefixed "video g of G" when grouped),
  *order* (sort + direction + group as text, the live Headers fold chip),
  *view* (the live A−/A+ pair, the List-as mode as text). Nothing in the
  strip edits a filter — tapping its text reopens the rows. Focus and mode
  are remembered per device. Headers and cards are untouched.
- **Row 1 — content**: Scope (All · YT-subscrip · Substack · My adds ·
  Campaign — provenance only, no group privileged; "YT-subscrip" (key
  `yt_subscribed`) = your subscribed YouTube channels, neither
  campaign-found nor manually added) · Source (only sources present in
  available ∩ scope, alphabetical, each with the channel's running hype
  average; under Scope = Campaign it lists the campaigns instead, each
  with the search phrases that found videos — "all of <campaign>" then
  the phrases; a selection that narrows away resets to All with the
  yellow side-effect fill) · Category (any position in the ordered tag
  array) · Domain · Age (≤ 2 days … ≤ 1 year, by publish date).
- **Pinned, far right, never scrolls — Queued**: `Q shown` / `Q hidden`
  removes queued nuggets from the list ("already decided").
- **Row 2 — order**: Group (None · Video) · Sort · ▲▼ · Search (Aa · ≈ · include mod-rat). Group never
  changes Sort (2026-09-19). A tap on a card (stars, A/V/R, K) never
  moves it; the declared order returns on the next filter/sort change.
  Sort keys, every one both directions (ascending is the weeding view):
  **Appeal** (personal_score — a prediction of how much you will like it)
  · **Coach** (expert_score — the mentor's value-per-minute) · **Broccoli**
  (the regression residual: the coach's score above what your appeal
  predicts — good for you, not what you crave; NOT a raw subtraction) ·
  **Needs-viz** (0–100, does understanding need the screen; nulls last) ·
  My_rating · YT_views · Duration · Date-pub · Date-add (manual add, else
  discovery) · Date-dug (when it entered the pile; ascending = expiring
  soonest) · Date-Q · Date-rev.
- **Row 3 — judgment + utilities**: Rating (All · Unrated · 5★ · ≥4★ · 3★ ·
  Pickled 1–2★) · Expired (hidden / shown; re-admits unrated nuggets past
  their categories' TTL — each wears "expired: <tag> <N>d" naming the tag
  whose TTL fired) · A− / A+.
- **Search group (row 2, after Dir; 2026-11-09)**: a text field with two buttons. **Aa**
  (or Enter) runs a Words search through yt-review's `/search` (exact words in
  the headline and abstract; quotes make a phrase, a leading minus excludes, OR
  between words). **≈** runs a Meaning search against the laptop's search
  server (the closest 200 by sense). **include mod-rat** widens both to the
  model's rationale. The hits are a filter like the others: every other
  filter and count applies inside them. A Meaning search sets Sort to
  **Meaning** (closest first) and gives back your Sort when cleared; **✕**
  clears. The text, kind and toggle are saved with the other filters and the
  search runs again on reload. The Meaning server address defaults to
  `http://localhost:8765`; the capture page's setup box has a "Meaning server
  address" field (`localStorage` `cr_meaning_url`) for reaching the laptop from
  another device.
- **Chip fills**: grey = app default; mint = your choice (a value equal to
  the default reads grey); yellow = a side-effect of another control
  (decays when you touch this one); greyed = not applicable.
- **Header count** reads `N listed / M available`: available = rating +
  expired + hide-queued only, content filters ignored — the ratio shows how
  much your scope choice is hiding.
- **Group=Video**: multi-nugget videos under a collapsible header ("X
  nuggets in Y" with channel, date, hype ±N, reprocess generation, header
  stars that rate every unrated nugget in bulk, the group Q badge, and a
  Watch link for the whole video). Groups order by their best nugget under
  the declared sort; nuggets inside a group keep the declared order.
  Singletons stay plain cards.
- **Cards**: headline (tap to expand), channel, date, domain, category
  chips (primary first), provenance chips (`substack`, `manual add`, and
  for campaign nuggets `campaign: <name>` + `q: “<search phrase>”`), `A<n>`
  appeal and `C<n>` coach scores, `coach ±N` in Broccoli sort, `viz <n>`
  when needs_viz ≥ 50, ★n, the Q badge.
  Expanded: the abstract, rationale, Watch link, a second **K** (the
  keeper button again where the reading ends; it and the card-line K show
  and change together), stars. An opened card is scrolled so its top sits
  just under the sticky controls (2026-10-28). Watch links open
  at the nugget's start, clamped so a link never lands past `duration −
  30 s` (spec §7: the processor clamps at write time, the viewer clamps for
  display).
- **Second-dimension stripe**: each card's left edge is colored by the
  score the current sort ISN'T showing (coach everywhere; appeal under
  Coach and Broccoli sorts) — green ≥ 75, gold ≥ 85.
- Substack nuggets wear a `substack` chip and **📖 Read now** links to the
  post; no Q badge (posts are read, not watched; needs_viz is null).
- Campaign nuggets get no special treatment; the legend under their stars
  carries the reminder that ratings teach the campaign.
- Cards you rate or queue stay **pinned in place** until the next
  filter/sort/group change, so acting on a card never yanks it away
  mid-tap.

## Lists as delivery modes (viewer-spec §13, 2026-08-23)

The three lists are a MODE of the viewer, not a separate page: the
**Listed (A/V/R)** dropdown on row 3 — All · Hide listed · Audio only ·
Video only · Read only — limits the visible set to one list and shows the
**player bar**; every other widget (Scope, Source, Category, Domain, Age,
Rating, Sort/Dir, Group, counts) keeps working, and playback follows the
current sort. The list you chose is a DELIVERY MODE: Read renders text
(post text, or a video's transcript opened at the nugget's time; Done
stamps played), Audio renders ears-only (post text voiced with the phone's
voice, a post's audio enclosure in our own player, a video's audio via the
in-page clip or the YouTube app — `video → YouTube app` in the bar, Premium
keeps it playing under lock inside the nugget-audio playlist), Video renders
player + screen (the video; audio over a static image; text as a slide).
**Played** (row 3) hides items a renderer finished; **K** = Keeper ("I
expect to use this idea near or mid-term"), also a Rating-dropdown filter.
Listed items ride along with any load so a list is whole under any Scope.
`clips.html` now forwards into the viewer. In-page audio playback: Videos order newest-
queued first; clips inside a video play in storyline order. A clip runs
from the nugget's clamped start to the next queued nugget's start in the
same video, else `start + clip_default_seconds` (a `yt_params` knob, 120 s,
editable on the ops page), capped at the video's end. **Start** requests a
screen wake lock and drops a pocket guard (a full-screen overlay that
swallows touches; press-and-hold 1.5 s unlocks); the IFrame player chains
clips on the ENDED event; ▶▶ / ◀ skip; tapping a list item jumps. Known
limits: embedded playback pauses when the screen locks (hence the wake
lock), and Media Session handlers are best effort — the embed's own media
session may win on some devices. Acceptance test (spec §10.2): one tap on
Start must carry into the second clip with no touch, on the phone.

The Audio list and built playlists play what the player bar's **Play**
pulldown says (card, full or both; saved per device, default card): the
card's synthesized audio, the item's synthesized audio when it has
finished, else its own audio (a video through the chosen route, a post's
audio file in the viewer's own player, or the first embedded YouTube video
of a post through the same route when it has no audio file). A video played
as its own audio plays whole, from 0:00 to its end, not the nugget's clip
(the in-page route has no end bound; the YouTube app opens at t=0s); the
Video list still plays clips. An entry with
nothing to play is skipped and named. The builder row's **Item source** pulldown (synth,
pref-native, only-native; saved per device, default only-native) and one
commit button replace the three commit buttons; an A tap and a commit send
both choices, and the server makes only what the pair calls for (the
matrix of `working_docs\unapproved-draft-backup-dump\tts-audio-ops-plan-2026-10-29.md`,
part 2). The visible items follow the same Play pulldown in Audio mode, over
the units already rendered (card: the card's audio; full: the item's synthesized
audio, else its own audio, else skipped by name; both: the card then the item;
a post is voiced once for its listed nuggets); they play files only, never in a
phone voice, and Read mode is unchanged. A
rendered entry whose render is still in flight is waited for while it advances
(a poll every 5 s; the bar reads "rendering audio… N of M ready"; playing starts
with the first chunk and runs on through those finished since) and is skipped
and named once the finished or pending count has not changed for 3 minutes.

One **Voice** pulldown sits at the far right of the player bar's controls (saved per
device, `tts_voice_choice`; it replaces the "voice for text items" pulldown and
the builder row's Voice pulldown). It lists the 11 synthetic voices (the
`yt_params` default marked) and then every reading voice the phone offers, shown
"phone: <name>" and refilled when the phone's list changes. It is read when
something is added: an A tap and a commit send it as `voice`, and each playlist
item stores it (`vendor.model.voice`, or `phone:<name>`). A synthetic voice is the
voice of every file the add makes, and the item's `/tts-urls` request asks for that
voice. A phone voice makes no file: at play time the phone reads the card (headline,
source title, content, coach's note) or the full text (a post's body, or the
video's transcript) aloud in the stored voice, else the device's default voice,
per the plan's phone-voice matrix (part 5): full with pref-native or only-native
plays the item's own audio when it has some; pref-native without any is read;
only-native without any is skipped and named (under both, the card is read and the
item left out). The speed pulldown applies to reading and to audio files.

The header strip of the viewer shows pipeline status when quiet (month-to-
date cost, Supadata usage, drift verdict) and turns into an alarm line when
something needs attention.

`ops.html` (same key): read-only ops page — burn-rate cards that name the
resource AND the consumer, pace ratios (blue <0.5× · green ≤1× · yellow
≤1.3× · red >1.3×), per-query campaign yields, channel economics with a
sortable source column, and every tunable number live from `yt_params`.

## Deploying

Push to `main`; GitHub Pages serves the repo root. Before a push that
touches `ops/index.html`, run the page's whole script under stubs (a node
`vm.runInNewContext` of the script with a stubbed document and window) and
read how far it gets: a declaration-order fault throws at load and no table
renders, which a parse check cannot see (2026-10-19, fail event e515; the
broken page was live about four minutes). The API base URL is
hardcoded in `view/index.html`, `view/clips.html`, and `ops/index.html`.
Phone note: an N-add installed before 2026-08-23 keeps the old whole-site
scope until it is uninstalled and reinstalled from `capture/`; until then
Chrome reports the viewer and ops as "already installed".
