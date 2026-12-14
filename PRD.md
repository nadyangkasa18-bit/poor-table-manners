# Poor Table Manners — Product Requirements Document

**Version:** 0.1 · Draft for review · 13 December 2026 (Jakarta)
**Working name:** Poor Table Manners (not trademark or domain cleared)
**Owner:** Founder / product designer
**Product:** Mobile-first social gaming website
**Business model:** Free-to-play; ads on eligible public content, optional premium experiences later.
**Immediate goal:** Test a dummy prototype tonight. No public launch or paid services yet.

## 1. Executive summary

Poor Table Manners is a collection of original, browser-based games designed for people who are physically together. It turns a dinner party, group holiday, game night or ordinary gathering into an experience without requiring an app, physical cards or account setup. The initial hypothesis is that a host discovers a free game, invites friends, and some guests become future hosts. Organic search and shareable links grow distribution; ads on public content pages and later optional paid expansions monetize repeat use.

**Positioning:** Good food. Bad intentions. Sophisticated visual design, playful social mechanics, minimal screen time. Unlike a generic prompt generator, the product offers clearly defined, testable game rules and distinct play modes.

## 2. Problem, audience and jobs to be done

- Primary: social hosts aged approximately 23–40 who want an easy, entertaining group activity without planning or buying a physical game.
- Secondary: friends, couples and travellers who join spontaneously and may become hosts later.
- Future: weddings, celebrations, larger events and corporate groups.
- Host JTBD: When friends gather, help me find a game that fits the group and start quickly, so I can keep the evening moving.
- Guest JTBD: When someone invites me, let me understand and participate with almost no setup or awkwardness.
- Returning player JTBD: Help me find a fresh game or edition, not the same prompts every time.
- Assumptions to validate: willingness to use phones briefly; appeal of secret missions to mixed groups; repeat hosting frequency; international English audience; ad revenue versus paid packs.

## 3. Goals, principles and non-goals

- First meaningful interaction within 60 seconds for pass-the-phone games; multiplayer host setup target under 90 seconds and join under 30 seconds.
- No mandatory human-facing account signup for guests. Anonymous backend identities are permitted later.
- In-person conversation is the focus; no ads during active play or private invitations.
- Games are opt-in, skip-friendly, accessible and replayable; no forced disclosure, humiliation, risky challenges, or drinking requirements.
- Reuse game content, components and room infrastructure; avoid a one-off architecture for every title.
- Non-goals for V0/V1: native apps, public matchmaking, chat, user-generated public content, AI-generated live prompts, subscriptions, payments, complex roleplay campaigns, physical products, or alcohol-dependent gameplay.

## 4. Phases and exit criteria

Timings below are proposed targets, not commitments. Move forward when the gate is met, not just when a date arrives.

| Phase | Scope | Exit gate |
|---|---|---|
| P0 — tonight | Existing HTML prototype: landing, catalogue, two games, mock ad slot, basic privacy notes; no backend | Host completes setup and guest flow on two phones using a shared preview URL; debate timer works; no critical errors; collect initial playtest notes |
| P1 — public MVP (weeks 1–2) | Next.js or equivalent static-first architecture, five games, routes, content library, analytics, accessibility, policies, SEO | Five games playtested; no high severity issues; 10 external groups complete a game; public pages indexed/eligible for review; commercial hosting confirmed |
| P2 — multiplayer (weeks 3–4) | Supabase Auth, Postgres, Realtime, private rooms, host controls, reconnect, voting/results | 4–12 devices can finish a room; cross-room and private-data security tests pass; no duplicate votes or assignments; reconnect works |
| P3 — monetization & growth (month 2+) | AdSense application, consent, compliant ad slots, search content, seasonal packs, referral attribution | Approved site before live ads, consent tested, cost controls active; compare completion/retention before and after ads |
| P4 — premium experiences (after demand) | Host-paid packs, one-time party pass, custom games, optional accounts, brand partnerships | Payment and entitlement tests pass; validate conversion, contribution margin, refunds and repeat purchases before expansion |

### Phase 0: tonight's scope

P0 uses the existing dependency-free prototype rather than rebuilding everything. It supports a genuine non-commercial playtest only. A preview deployment is required to test cross-device invitations; opening a local file alone does not make its links accessible to others.

P0 must-have checklist:
- [ ] Create a private personal GitHub repo named `poor-table-manners`; upload starter package to the default branch.
- [ ] Import the repository in Vercel; select Other/static project, root directory repo root, no build step for the HTML starter. Verify preview access for testers without exposing other projects.
- [ ] Test homepage, mobile layout, catalogue and both game rules.
- [ ] Secret Agenda: choose 4–12 guests, generate two distinct missions per guest, copy individual invitation links, reveal/hide and mark missions complete; manual score at dessert.
- [ ] Unpopular Opinions: draw an opinion, start/pause/reset timer, next opinion, manual voting.
- [ ] Test invalid invite, unsupported clipboard, small viewport, browser back and refresh. Record known prototype limitations.
- [ ] Ask 2–4 friends to try the basic flow; later test with a full group of at least 4 guests.
- [ ] No live ad code, payment, real analytics tracking, Supabase, paid plan upgrade or public marketing.

P0 is deliberately not production-ready: game state is ephemeral; invitation IDs are not secure, encrypted or server-authorized; no shared room or scoreboard; a refresh may reset progress. The host can see assignment identifiers and no claim of cryptographic secrecy is made. Visual ad placeholders do not earn money.

## 5. Information architecture and core flows

Public: Home → Game library → Game details (rules, player count, duration, mode) → Setup → Game. Additional public pages: how to play, hosting guides, occasion collections, about, contact, privacy and terms. P1 routes: `/`, `/games`, `/games/[slug]`, `/guides/[slug]`, `/collections/[slug]`, `/about`, `/privacy`, `/terms`, `/contact`.

Local play: Select game → configure group/options → reveal first card → next card/round → score or recap → replay or other game. Back/exit warns if progress would be lost. One device may be passed around.

Multiplayer (P2): Host picks game → creates private room → link/QR + short code → guest enters nickname → lobby → host starts → each guest receives role/prompt → synchronized rounds, voting or private actions → reveal → scoreboard → replay or leave. Guest can reconnect with same anonymous identity; room membership and assignments are server-authorized.

P2 private routes: `/join`, `/room/[code]`; do not index these routes, and do not place ads or trackers containing private room details on them. Room code is a locator, not authorization. Use strong invitation tokens, rate limiting and scoped identity.

## 6. Game catalogue and mechanics

| Game | Mode | Players | Duration | Phase |
|---|---|---:|---|---|
| The Secret Agenda | Share individual links; later rooms | 4–12 | Entire dinner | P0, P2 upgrade |
| Unpopular Opinions | Pass phone | 3+ | 15–30 min | P0 |
| Would You Rather: Unhinged | Pass phone | 2+ | 10–20 min | P1 |
| The Social Experiment | Local prediction; later anonymous voting | 4–12 | 20–30 min | P1/P2 |
| The Committee | Local negotiation; later secret roles | 4–10 | 20–40 min | P1/P2 |
| Who Said That? | Private submissions and guessing | 4–12 | 20–30 min | P2 |
| The Auction House | Secret objectives, bidding and results | 4–10 | 30–45 min | P2/P4 |
| The Weekend Away | Negotiation with hidden agendas | 4–8 | 45–60 min | P4 |
| A Scandal at the Table | Immersive character-based story | 6–10 | 60–120 min | P4 |

### Game G01 — The Secret Agenda
- Objective: complete secret social missions without giving them away. Example: get someone to propose a toast to something ordinary.
- P0 rules: each guest receives two distinct missions, 1 point per completed mission, self-reported, reveal at dessert; ties shared. Skip any uncomfortable mission. Host distributes individual links manually. 24 original prompts in prototype; expand to 60+ and categorize by difficulty/occasion in P1.
- P1: support card replacement before play, no duplicates unless deck exhausted; if insufficient cards, show clear error. Optional time limit; group chooses when to reveal.
- P2: server shuffles assignments once in atomic start transaction; guests only see their own assignments; host sees completion counts but not secrets before reveal; shared scoreboard after reveal. Optional rival missions and counterintelligence after basic loop validates.
- Acceptance: 12 guests x 2 missions produces 24 unique assignments; guest A cannot fetch guest B's private card; invalid/expired invites show recoverable errors; repeated start cannot redeal; skip and reveal behavior is documented.

### Game G02 — Unpopular Opinions
- Objective: defend absurd positions regardless of personal views. Example: every group chat should have an elected mayor.
- Each round: select speaker, show prompt, start 60-second timer, table votes on persuasive performance by show of hands, pass device. P0 manual scoring. P1 optional local score tracker, 40+ prompts, round count and 30/60/90-second settings.
- Acceptance: no duplicate prompts until deck exhausted; timer starts, pauses, resumes and resets; skip works without penalty; end state offers replay or catalogue.

### Game G03 — Would You Rather: Unhinged
- Show two equally ridiculous choices, vote and explain. Optional predict majority first. 40+ paired choices. No mandatory scoring; skip option.

### Game G04 — The Social Experiment
- Read hypothetical question; players privately predict the majority answer using paper or pass-phone input; then reveal actual votes. 1 point per correct prediction. Later live anonymous voting. Ties count as correct if prediction matches any tied top answer.

### Game G05 — The Committee
- Each round, agree on an absurd decision within a time limit (e.g., choose a group holiday rule). P1 local roles optional; P2 privately assign incentives. Score only after decision; allow stalemate rather than forced consensus.

Content guidelines: original prompts only; avoid coercion, unwanted touching, sensitive disclosures, real-world accusations, sexual harassment, unsafe acts and targeted insults. Offer skip freely. Keep an editorial review checklist, locale tags, tone/age suitability, and version history. Playtest actual mechanics, not just copy. Game names are provisional.

## 7. Functional requirements and acceptance criteria

| ID | Requirement | Priority / phase | Acceptance |
|---|---|---|---|
| FR01 | Browse game library | Must P0/P1 | Game title, player count, duration and mode visible; tap opens game details |
| FR02 | Setup and rules | Must P0/P1 | Invalid player counts blocked; rules readable before start; users can return |
| FR03 | Randomized content deck | Must P0/P1 | No duplicate draw within a deck cycle; exhausted deck handled explicitly |
| FR04 | Mission distribution | Must P0/P2 | One distinct assignment set per guest; copy/share link works on hosted site; P2 checks private access |
| FR05 | Reveal/hide, skip, score | Must P0/P1 | State updates predictably; P1 progress retained locally where appropriate; no forced participation |
| FR06 | Timer and round controls | Must P0/P1 | Timer pause/resume/reset accurate after backgrounding in P1; timer stops on exit |
| FR07 | Results and replay | Must P1/P2 | Scoring rules clear; tie handled; replay resets old state; optional share without secret data |
| FR08 | Search/filter by group, mode, duration | Should P1 | Filters combine correctly; empty results show reset option |
| FR09 | Create/join private room | Must P2 | Unique active code, secure membership, capacity cap, nickname validation and recoverable invalid/expired code |
| FR10 | Host controls | Must P2 | Only host can start, advance, reveal, remove players or close; guest cannot invoke host actions |
| FR11 | Realtime sync and reconnect | Must P2 | Rejoining restores own state; versioned round state converges; clear offline status |
| FR12 | Private roles and voting | Must P2 | Each guest reads own private data; one vote per player/round; reveal only at permitted state |
| FR13 | Eligible ad placements | Should P3 | Only approved public content routes; explicit labels, no accidental-click layout or ads during play |
| FR14 | Consent and analytics | Must before tracking P1/P3 | Consent where required; no private prompts, invite tokens, nicknames or raw secrets in analytics |
| FR15 | Payments and entitlement | Future P4 | Verified webhook grants host entitlement once; replay-safe; failure, refunds and access expiration handled |

## 8. Experience, UI and design system

Editorial hospitality-inspired identity; cream, oxblood red, olive/sage and warm yellow; typography-led cards, simple original illustrations, expressive but readable copy. Working art direction only, not final brand identity. Mobile-first at 360px+, responsive desktop; keyboard operable, focus visible, semantic HTML, 44px touch targets where practicable, WCAG 2.2 AA target, contrast and reduced-motion checks. Avoid exposing private information on shared screens. Screen inventory: home, browse, details, setup, card, timer, results, join, lobby, host game, guest game, reconnect, errors, about/privacy/terms/contact. Required states: loading, empty, validation, expired, room full, host disconnected, offline, duplicate name, refresh/rejoin, deck exhausted, ad blocked, no consent.

## 9. Technical architecture

- P0: static HTML/CSS/JS, no dependencies or secret keys; content bundled in client. GitHub private repository → Vercel preview. Static site can also be run locally.
- P1: proposed Next.js App Router + TypeScript, static/SSR content for search, client components for gameplay. Content in versioned JSON/TS files. Shared game engine, components and test utilities. Use a framework only once it helps routing/reuse, not as a blocker tonight.
- P2: Supabase Postgres for persistent rooms and state, anonymous Auth for identity, private Realtime channels for updates. Server-controlled actions via validated API routes or carefully scoped database RPC; database is authoritative, clients render state. No login UI required for anonymous users.
- P3: analytics with consent and privacy filtering; AdSense approved public pages; budget limits and performance monitoring. P4: verified payment provider webhooks and entitlement storage.

Suggested structure for P1+: `app/`, `components/`, `games/`, `lib/`, `content/`, `supabase/migrations/`, `tests/`, `docs/`. Initial repo can remain plain HTML. CI: lint/typecheck/build/unit tests, preview deployment, browser smoke tests and migration tests. Protect main when collaboration expands. Keep secrets in local ignored env files and Vercel project settings. Never commit service-role keys or credentials.

### Supabase data model (proposed, P2)

| Table | Important fields / constraints |
|---|---|
| rooms | id UUID, code unique among active rooms, host_user_id, game_slug, game_version, status, round_no, state_version, created_at, expires_at |
| players | id UUID, room_id FK, auth_user_id, nickname, joined_at, status; unique(room_id, auth_user_id) |
| rounds | id, room_id, round_no, state, started_at, deadline_at; unique(room_id, round_no) |
| assignments | id, room_id, player_id, prompt_id, state, points; unique(room_id, player_id, prompt_id); game-specific uniqueness enforced transactionally |
| votes | id, room_id, round_id, player_id, choice; unique(round_id, player_id) |
| results | room_id, player_id, total_score, finalized_at; unique(room_id, player_id) |
| entitlements (P4) | id, host_user_id, product_id, payment_ref unique, expires_at, status |

No public read access to these tables. RLS enabled everywhere; member-only room/player reads, own assignment/vote reads before reveal, host-only state transitions with explicit server validation. Do not include private assignments in shared broadcasts. Realtime is transport, not source of truth. Use transactions and idempotency keys, rate-limit joins/creates, cap room size, validate all inputs, expire room/invite tokens, add abuse reporting if needed. Use secure random codes plus invitation secrets; do not trust nicknames, client score, or URL IDs as identity. Use anonymous auth with CAPTCHA/rate limits when public. Proposed room expiry: 24h after creation or shortly after completion; delete personal room data within 7 days, with separate opt-in aggregated metrics. Confirm retention and legal obligations before launch.

State machine: lobby → active → reveal → completed → expired; host can cancel from lobby/active. Each round: waiting → prompt → voting/action → locked → result. Reject invalid transitions and stale versions. Disconnect: short grace period and reconnect using same authenticated session; host departure pauses host-dependent games; explicit transfer of host only if implemented safely. Concurrent start/reveal requests must be idempotent.

Supabase setup later: create separate dev/prod projects, enable anonymous auth, configure database migrations/RLS, private Realtime authorization, use public project URL and publishable key in frontend, keep privileged credentials server-only. Do not connect production data to previews; use separate preview configuration. No Supabase project or paid resource is needed tonight.

## 10. Monetization and acquisition

P0: mock ad slot, no scripts. P1: original public content (rules, hosting guides, game pages) and privacy/contact pages; establish real traffic and quality. P3: apply to Google AdSense after site is ready and commercial hosting confirmed. Add approved publisher configuration/ads.txt when applicable; consent management where required; manual display units on public guides/catalogue, no ads in private rooms, invites, timers or active games. No ads next to buttons, no incentivized clicks, no automatic refresh designed to manufacture impressions, no misleading labels. Disable if no consent where required, and tolerate blockers/no fill. Review ad impact on accessibility and layout stability. Approval and revenue not guaranteed. Keep brand safe and monitor policy issues. The site operator is responsible for compliance and tax/payment setup.

Later revenue hypotheses: $2.99–5.99 premium packs, $4.99 time-limited host pass, $9.99–19.99 personalized experience, sponsorships. Prices are experiments, not commitments; no subscription initially. Use verified provider eligibility for Indonesia and clear refunds/terms before launch. No real ads or checkout until configured and approved.

Illustrative ad model: 10,000 monthly visitors × 3 monetizable page views × $3 page RPM / 1,000 = $90/month gross. At $20 hosting, $70 before domain, taxes, database and other expenses. Actual eligible views/RPM may be much lower, including zero. Do not buy traffic to inflate ad impressions.

Acquisition: dedicated unique searchable game pages (dinner party games, secret missions, funny debate topics, couples night); useful hosting guides, seasonal collections, Pinterest and faceless editorial social posts; shareable links and end-game cards. No thin duplicate SEO pages. Use metadata, canonical URLs, sitemap, robots rules, index public content only. Test organic queries rather than assuming volume.

## 11. Measurement and validation

North star: weekly completed group game sessions (local game = one completed device session; multiplayer = one completed room; deduplicate by session/room ID). Supporting metrics: game detail → setup conversion; setup → start activation; starts → completions; median time to start; guest join success; play again rate; host return within 30 days (only where privacy-safe measurement is possible); referral starts; revenue per 1,000 eligible page views; infrastructure cost per 1,000 sessions.

Proposed initial targets, not baselines: 10 independent completed external groups; ≥70% of started sessions complete; median pass-phone time to start ≤60 sec; ≥90% valid room joins succeed; ≥80% playtest respondents say they'd play again or recommend. Small samples are directional. Track game type/mode/phase and source, not secrets or nicknames. No cross-device identity inference without consent. Define and validate events before interpreting dashboards.

| Event | Trigger | Safe properties |
|---|---|---|
| game_viewed | Game details rendered | game_slug, mode, source |
| setup_started | Host opens setup | game_slug, mode |
| game_started | First playable round/confirmed room start | session_id (non-secret random), game_slug, mode, player_count_bucket, game_version |
| invite_shared | Share succeeds, not just tap | game_slug, share_method |
| room_joined | Membership confirmed | game_slug, mode, source |
| round_completed | Round transitions to result | game_slug, round_index |
| game_completed | Explicit end/result | session_id, game_slug, mode, duration_bucket |
| replay_started | New session from results | game_slug, previous_game_slug |
| game_error | Recoverable or fatal error | game_slug, error_code, phase (no raw error payload) |
| ad_slot_rendered | Approved eligible ad container rendered | public_page_type, slot_name (provider metrics authoritative) |
| purchase_completed | Verified payment webhook P4 | product_type, currency, value; no payment details |

Playtest protocol: test host and guest separately; observe time to first action, instructions understood, awkward or confusing prompts, device switches, scoring clarity and desire to replay. Record anonymous feedback; avoid collecting recordings or personal details without permission. Iterate based on observed failures.

## 12. QA, operations and launch checklist

- Unit: shuffle uniqueness, deck exhaustion, score/ties, room state transitions, timer, input validation. Browser: iOS Safari/Android Chrome/desktop, narrow screens, keyboard, reduced motion, copy links, refresh/back, offline/reconnect, blocked ads. Security: RLS own/other/outsider/host roles, cross-room access, guessed codes, repeated votes, concurrent starts, invite expiry, no private broadcast. P2 multi-device test 4–12 players; P1 analytics event validation and privacy checks.
- Performance targets: public pages LCP ≤2.5s, INP ≤200ms, CLS ≤0.1 at 75th percentile where field data available; reserve space for ads; lazy-load noncritical assets. Test real low-end phones. These are targets, not verified current metrics.
- Release: no critical bugs; policies and contact live; content rights confirmed; backups/migrations tested where relevant; spend limits/alerts configured; rollback path. Preview first, then production after explicit decision. Vercel Hobby is for personal non-commercial use; confirm appropriate commercial plan before commercial activity. No paid plans authorized yet.

## 13. Risks and open decisions

| Risk | Mitigation |
|---|---|
| Weak retention or boring prompts | Test actual dinner groups; prioritize fun and replayability over number of games |
| Guests unwilling to use phones | Pass-phone option, quick joins, minimal screen interactions |
| Low ad income or poor ad experience | Start with no ads, test eligible content, combine with optional premium only after demand |
| Data leaks/cheating | Private room security, server authority, RLS and adversarial tests; prototype clearly labeled non-secure |
| Scope creep | Two games tonight; five local games before real-time complexity |
| Hosting/payment costs | Confirm account plans, cap spend, defer paid products and monitor unit economics |
| Content/IP or name conflicts | Original content, trademark/domain checks before public launch, licensed assets |

Open decisions: final brand/domain; English-only versus Indonesian localization; target game tone and age suitability; whether a host should need an account for premium; which multiplayer mechanic to ship first; commercial plan budget and analytics provider; final legal/privacy retention policy. Proposed defaults: English, adults/PG-13 style humor, no guest accounts, Secret Agenda as first real-time upgrade, commercial launch only after approval of budget.

## 14. Setup and official references

- GitHub new repository: https://github.com/new — select personal account, private visibility, no initialization if pushing an existing local repository. Do not use work organization or personal credentials in chat.
- Vercel import: https://vercel.com/new — select repository; static prototype uses Other, no build command; share test preview only. Commercial plan guidance: https://vercel.com/docs/plans/hobby and https://vercel.com/pricing
- Supabase anonymous Auth: https://supabase.com/docs/guides/auth/auth-anonymous ; RLS: https://supabase.com/docs/guides/database/postgres/row-level-security ; Realtime authorization: https://supabase.com/docs/guides/realtime/authorization
- AdSense content readiness: https://support.google.com/adsense/answer/7299563 ; placement: https://support.google.com/adsense/answer/1346295 ; connection/review: https://support.google.com/adsense/answer/7584263

## 15. Current status / decision log

13 Dec 2026: User selected website-first, Vercel hosting via GitHub, and advertising exploration. Supabase considered, deferred until real-time need. Prototype files from earlier iteration are available; public deployment was blocked by Vercel 403. GitHub connector account resolves to `nadyangkasa18-bit` but has no repository-creation action; no repository has been created. Requested Notion destination was not accessible to the connector; this Markdown PRD is the portable source of truth until it can be imported there. No hosting, ads, payments, or database provisioned as part of this PRD.

**14 December 2026 update:** The repository has now been created by the founder at `nadyangkasa18-bit/poor-table-manners` (public at time of setup; private visibility recommended). The starter files are being initialized on `main`. Vercel deployment and Supabase integration remain separate steps.
