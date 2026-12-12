# Coding Relay — Product & Engineering Specification

**Version:** 1.2 (MVP specification, revised after product review and UI direction)  
**Status:** Ready for implementation; not yet implemented or deployment-tested  
**Product name:** Coding Relay  
**Repository:** `coding-relay`  
**Tagline:** Write. Pass. Solve.  
**Deployment target:** Vercel (Next.js web frontend only), Render (one long-running Node.js game server), Redis-compatible store for durable room snapshots, isolated code-judging service  
**Specification date:** December 11, 2026

> A real-time multiplayer coding game where players take turns solving algorithmic challenges together in one shared editor.

### Revision history

**1.2 (December 11, 2026)**: UI direction review.

1. **Visual direction.** Relay Track is the selected look: black ground, Barlow / Barlow Condensed for the interface and JetBrains Mono for code, with the relay track as the signature element (Section 4.1). A mono-terminal look is kept as a possible second theme (Section 16).
2. **Status colors.** Green now means "you can act" (your turn, ready, passed), amber means "soon or waiting on someone", red means "failed or error". On viewers' screens the active writer stays neutral; green marks only the viewer's own turn (Section 4.1).

**1.1 (December 11, 2026)**: product-owner review. Material changes from 1.0:

1. **Architecture.** The game server moves from Vercel Functions to one long-running Node.js service on Render. Room state is authoritative in memory, and Redis stores fenced write-through snapshots for restart recovery. Vercel hosts only the web frontend. This removes cross-instance event streams, lazy deadline reconciliation and leased judge-job ownership (Sections 5.2, 8.5, 9, 10.3).
2. **Early win.** A Submit wins if it was accepted during `playing` of the current game, even if the next writer has edited since (Section 3.3).
3. **Match length.** The host picks a total coding budget; the number of scheduled turns is derived from it instead of a fixed round count (Section 3.1).
4. **Submit limits.** A team Submit budget, an escalating cooldown after failures, and Submit counts in results (Section 3.6).
5. **Silent scope.** Silent rules apply only during planning, playing and judging; lobby and results chat stay open (Section 3.4).
6. **Waiting players.** Viewers see the active writer's caret and selection with a follow mode, the next player gets a heads-up, and everyone can Run locally (Section 4.4).
7. **Local Run.** Run executes public cases in the player's browser with Pyodide; the server judge handles only Submit and final judging (Section 10.5).
8. **Code sync.** The writer sends offset-based edit operations with a checksum; full snapshots are used for join, resync and recovery (Section 8.4).
9. **Lifecycle gaps.** End-game vote; host can remove members and lock the lobby; members disconnected at start are left out; explicit-leave rules; rematch from `judge_error` and `abandoned`; random problems do not repeat within a room (Sections 3.2, 3.3, 3.5).
10. **Credential storage.** Credentials persist per room in `localStorage`, so a player who closes the tab can return; `Join as a new player` keeps multi-tab testing possible (Section 11).
11. **One sandbox execution per judge job.** A Submit or final job runs all its cases in one execution with per-case limits and server-side comparison (Section 10.2).
12. **Playtest before hardening.** A real-player playtest (M4) comes before durability and polish work (Section 15).

## 0. Instructions for the implementing coding agent

This document is the standalone source of truth for a greenfield project. No previous chat, design files, or existing repository are required to understand the product. Read the entire document before implementing. Requirements marked **MUST** are release requirements; **SHOULD** are recommended unless a documented constraint prevents them; **Future** items are explicitly outside the MVP.

- Inspect the repository first. If it is empty, scaffold the project described below; otherwise preserve compatible existing work.
- Work in the milestone order in Section 15. Verify the deployment path (Vercel web app ↔ Render WSS game server across devices) before committing to the full UI implementation. Prove the game is fun in the M4 playtest before durability and polish work.
- Prioritize a playable, reliable multiplayer loop over visual extras. Do not substitute a single-browser simulation for real networked multiplayer.
- Use strict TypeScript, small modules, typed/validated events, tests, and a lockfile. Keep the domain rules separate from transport, persistence, and React components.
- Do not add paid services, provision accounts, deploy publicly, or commit secrets without the project owner's authorization. Document setup requirements and blockers instead.
- Maintain `README.md`, `.env.example`, and a short `AGENTS.md` referencing this specification. Record consequential deviations in `docs/DECISIONS.md`; do not silently change game rules or architecture.
- No generated mock judge result may be shown as a genuine result. Development fakes must be explicitly labeled and disabled in production.

The numeric defaults and implementation choices below are proposed MVP decisions, not historical facts or existing infrastructure. They are intentionally concrete so development can proceed without repeated clarification.

## 1. Product vision

Coding Relay combines collaborative programming, a relay race, and interview-style algorithmic problem solving. Two or more human players join the same private room from separate computers. They see the same problem and the same evolving source file, but **only one player may modify that file at any moment**. That player has a limited turn. When time runs out or the player passes the baton, editing authority transfers to the next player. The team wins by passing every required test case within the game rules.

The central experience is not simply solving a problem faster. Players must understand someone else's unfinished work, anticipate handoffs, write understandable code, recover from mistakes, and trust their teammates. The visual signal of receiving editing control is a distinctive green glow around the game workspace.

### 1.1 Audience and positioning

- Friends who enjoy programming puzzles and multiplayer party games.
- University CS students, programming clubs, hackathons, and peer learning groups.
- In the future, educational workshops and human–AI collaboration experiments.

Coding Relay should feel like a game first, not a corporate collaborative IDE, an interview proctoring tool, or a LeetCode clone. It should be accessible by URL without installation or account registration.

### 1.2 Design principles

1. **One problem, one shared file, one writer.** Never allow simultaneous authoritative edits in the same team.
2. **The baton is the game.** Turn changes must be obvious, immediate, and satisfying.
3. **Low friction.** A guest can create or join a room with a nickname and invite code.
4. **Shared success.** Everyone wins or loses together; no individual scoring in MVP.
5. **Fair and resilient.** All players see the same authoritative code, deadline, and results, including after reconnecting.
6. **Safe by design.** Untrusted code must never execute inside the application backend.

## 2. Scope and release criteria

| Capability | MVP | Future |
| --- | --- | --- |
| Players | 2–6 guests per private room | Larger rooms, spectators, matchmaking |
| Communication | Classic (text chat), Silent (no in-app communication beyond code) | Voice, Blind Relay |
| Editor | One Python 3 source file, real-time read-only viewing | More languages, multi-file challenges |
| Problems | 10–20 original interview-style challenges; ship at least 10 | Curated packs, community submissions |
| Game | Timed round-robin turns within a match-length budget, pass baton, local Run, budgeted Submit, win/lose | Team Battle, Debug Relay, AI teammates |
| Results | Team result, elapsed time, Submit counts, per-turn history and final code | Interactive replay, accounts, rankings |
| Storage | In-memory authoritative rooms on one game server; Redis write-through snapshots with TTL | Room sharding across servers, persistent history / Supabase |
| Devices | Desktop-first responsive website | Full mobile coding experience |

Out of scope for MVP: public lobby, public user profiles, OAuth, payments, ELO, voice/video, AI hints or autocomplete, AI players, multiple editors, CRDT/OT, anti-cheat browser lockdown, importing GitHub repositories, and real LeetCode integration.

The MVP is complete only when real users on different devices can create a room, finish a match, recover from disconnections, and obtain an actual sandboxed judging result on the production deployment (Vercel web app + Render game server).

## 3. Core rules and game lifecycle

### 3.1 Room configuration

Only the host may change settings before starting. A material setting change resets non-host ready flags. Validate all values on the server. Freeze settings and roster at game start.

| Setting | Default | Allowed values |
| --- | --- | --- |
| Capacity | 4 | 2–6 |
| Mode | Classic Relay | Classic / Silent |
| Language | Python 3 | Python 3 only |
| Problem difficulty | Easy | Easy / Medium / Hard (if available) |
| Problem selection | Random within difficulty | Random or specific available problem |
| Planning duration | 30 seconds | 0, 30, 60 seconds |
| Turn duration | 60 seconds | 30, 60, 90, 120 seconds |
| Match length (total coding budget) | 10 minutes | 6, 10, 15 minutes |
| Submit budget | Auto | Auto, 3, 5, Unlimited (Section 3.6) |
| Turn order | Join order | Join order; random shuffle optional |

**Turn schedule.** The number of scheduled turn slots `S` is derived at start from the frozen roster size `N`, match length `B` and turn duration `T`: `S = max(N, ceil(B / T))`. Slots go round-robin over the frozen roster, so the last round may be partial. Example: A, B, C, D with a 10-minute budget and 60-second turns gives `S = 10`: A → B → C → D → A → B → C → D → A → B. This keeps the total coding time about the same whatever the room size, so problem difficulty does not depend on how many people joined. A round is one traversal of the roster; display `Turn k/S` and `Round r/ceil(S/N)`. Every player gets at least one turn, so a short budget with many players can exceed `B`. Before start, the lobby shows the resulting maximum coding time (`S × T`, excluding planning and final judging) and turns per player. Early passes shorten the match. A skipped disconnected player's slot still counts toward `S`. With the allowed values, `S` is at most 30 (15 minutes of 30-second turns).

### 3.2 State machine

```mermaid
stateDiagram-v2
    [*] --> Lobby
    Lobby --> Planning: Host starts / planning enabled
    Lobby --> Playing: Host starts / planning disabled
    Planning --> Playing: Planning deadline
    Playing --> Playing: Pass / turn expires / skip
    Playing --> Judging: Final turn ends
    Playing --> Won: Submit accepted during Playing passes full suite
    Judging --> Won: Frozen version or a pending in-game Submit passes
    Judging --> Lost: Frozen version fails and no pending Submit can still pass
    Judging --> JudgeError: Infrastructure failure
    JudgeError --> Judging: Retry same frozen solution
    Lobby --> Abandoned: Room expires / all leave
    Playing --> Abandoned: All players absent beyond grace / end-game vote passes
    Planning --> Abandoned: All players absent beyond grace / end-game vote passes
    Won --> Lobby: Host creates rematch
    Lost --> Lobby: Host creates rematch
    JudgeError --> Lobby: Host creates rematch
    Abandoned --> Lobby: Host creates rematch (room not expired)
```

`Judging` represents the final locked evaluation. In-game Submit jobs are tracked independently while the game remains `Playing` and may still complete during `Judging`. Run is local to each browser and never changes game state (Section 10.5). `JudgeError` is not a player loss, and it never traps the room: players may retry (bounded) or the host may start a rematch. `Abandoned` records why the game ended (`endReason`: all players absent, or an end-game vote).

### 3.3 Step-by-step gameplay

1. **Create or join.** Enter a nickname, create a room or join via six-character case-insensitive code / invite URL. Server issues an opaque guest session credential and stable player ID; the browser keeps the credential so the player can return to the room after closing the tab (Section 11).
2. **Lobby.** Host configures settings. Players toggle Ready. The host may remove a member and may lock the room to new joins. Host can start with at least two connected players and all connected non-host members ready (host implicitly ready). Members who are disconnected at that moment are removed from the room and left out of the frozen roster; they can join a later rematch. No late joiners after start; roster members may reconnect.
3. **Planning.** Reveal the problem and starter code. All editors are read-only. Classic players can plan in chat; Silent players think independently. Server starts the planning deadline, or skips the phase if disabled.
4. **Active turn.** Server grants the baton to one player. The active player's workspace glows green, displays `YOUR TURN`, and enables editing. Other players' editors remain read-only, but scrolling, selection and reading are available. Everyone sees the same shared code and current countdown, and viewers see the writer's caret and selection (Section 4.4).
5. **Handoff.** The active player may click `Pass Baton`, or wait until the deadline. The next eligible player gets a `You're up next` notice before a scheduled deadline (Section 4.4). Passing forfeits remaining time; it does not transfer time or let players choose the next writer. The server commits the final eligible edit, increments the turn ID, and assigns the next eligible player in roster order. Nobody has write authority during an unresolved handoff.
6. **Run / Submit.** Any player may Run the public cases in their own browser (Section 10.5): the writer runs their latest local draft, viewers run the latest shared code. Run results are private to that player and never change game state. Only the active player may Submit. Submit sends the acknowledged code version to the server judge for the full suite, uses the team Submit budget and is subject to cooldown (Section 3.6). Everyone sees Submit status and results. The game clock keeps running during evaluation.
7. **Win early.** A Submit is judged against the immutable code version captured when the server accepted it. If that version passes the full suite, the team wins, provided the job belongs to the current `gameId`, was accepted while the game was `playing`, and the game is not already terminal. Edits made after the Submit, for example by the next writer, do not void the win. When the passing result is applied, the baton locks immediately and the winning version becomes the final code; later edits are kept only in the turn history, marked `after solve`. Failed Submits do not end play.
8. **Last turn.** At the final turn's end, freeze the current acknowledged code, transition to `Judging`, and evaluate all required cases automatically. Players cannot edit during final judging. Reuse a completed full verdict for the exact same game and version if available; otherwise launch or adopt the corresponding job. Final judging never uses the Submit budget. If an in-game Submit is still pending when `Judging` starts, let it finish: the team wins if either that Submit or the frozen version passes. The game is lost only when the frozen version has a failing solution verdict and no pending Submit can still pass. If the final job hits an infrastructure error, wait for any pending Submit before entering `judge_error`; a pending Submit that passes still wins.
9. **Results.** Show success/failure, team metrics, turn history, final code, and rematch / home actions. On infrastructure failure, show retry instead of reporting a failed solution; once retries are exhausted, rematch and home remain available.

### 3.4 Communication modes

**Classic Relay:** Everyone sees edits live; text chat is available in every phase, including while a player waits for the baton. Comments in code are allowed. Voice chat is deferred.

**Silent Relay:** Silent rules apply only while the game is in `planning`, `playing` or `judging`. During those phases there is no text chat, quick messages, voice, reactions or other in-app communication channel. Viewers' cursors and pointers are never shared; the active writer's caret and selection are shown because they are part of editing (Section 4.4). Code and comments are allowed and are the intended means of passing context. In those phases the server MUST reject chat requests, not merely hide the UI. Chat is open in the lobby, so players can coordinate before starting, and in `judge_error` and terminal phases, when the code is frozen and players can say "gg". Lobby messages are hidden while Silent rules apply. This mode is an honor-system game rule: external Discord, phones, AI tools, copy/paste and other applications cannot reliably be prevented. Do not advertise it as anti-cheat or exam proctoring.

### 3.5 Disconnects, host changes, rematches

- Refreshing, closing and reopening the tab or browser, or a transient network interruption restores the same player, roster slot, and current code using the stored guest session credential (Section 11). `connectionId` is distinct from `playerId`.
- During an active turn, a disconnected player retains the baton for a 10-second grace period or the original deadline, whichever is sooner. Reconnection restores access only if the turn is still valid. The clock never pauses. An expired grace causes a single skip; missing players at subsequent handoffs are skipped. A socket closing is not proof that a player is offline if a newer authenticated socket is already connected.
- Track presence in the game server's memory using WebSocket heartbeats (Section 9). Grace starts once disconnection is detected; abrupt network loss may not be detected instantly. An explicit leave takes effect immediately. If no connected players remain, lock edits and retain room state for up to 60 seconds. Server timers keep advancing scheduled slots meanwhile; if the match is still unfinished after that grace, mark it Abandoned.
- **Explicit leave.** In the lobby, leaving removes the member and revokes their credential; they may rejoin as a new player with the code if the room is unlocked and not full. During a game, leaving revokes the credential and marks the player `left`: their remaining slots are skipped, they cannot return to this game, and they stay listed in the roster and results. They may join the next rematch lobby with the code.
- **Removal and lock.** In the lobby only, the host may remove a member (credential revoked; the member sees `Removed by host`) and may lock the room so that no new player can join. MVP has no bans: a removed person can rejoin with the code unless the room is locked. A rematch unlocks the room.
- **Host transfer.** In every phase, host transfers to the earliest-joined connected player when the host explicitly leaves or exceeds a 30-second disconnect grace. During gameplay, host departure never prevents automatic turn advancement; host ownership affects rematch, not game-clock or editing authority.
- **End-game vote.** During `planning` or `playing`, any connected roster member may propose ending the game. It passes when a strict majority of connected roster members vote yes within 30 seconds (the proposer counts as yes; disconnected members do not count). Only one proposal may be open at a time, and a player whose proposal fails cannot propose again for 60 seconds. Voting does not pause the clock or lock editing. A passing vote moves the game to `abandoned` with `endReason: 'vote'`. The vote uses fixed Yes/No controls with no free text, so it is allowed in Silent mode.
- **Rematch.** The host may request a rematch from `won`, `lost`, `judge_error` or `abandoned` (while the room exists). Keep room code and connected roster but assign a fresh `gameId`, clear game/chat/result state, reset readiness, unlock the room, and return to lobby. No reuse of old turn or judge events. With random selection, skip problems this room has already played (`playedProblemIds`) until every problem of the chosen difficulty has been played, then start over; a specifically chosen problem may repeat.
- Default retention: 2-hour inactivity TTL for lobby/active rooms, 24-hour TTL for completed results. Refresh only on legitimate activity; use an absolute 24-hour room lifetime cap and bounded state. Finished results are temporary, not permanent accounts/history.

### 3.6 Submit budget and cooldown

Submit is the only server-judged action during play. It is limited so that the hidden-test pass count cannot be used as a free oracle, and so that a Submit is a team decision.

| Rule | Default |
| --- | --- |
| Team Submit budget per game | `auto` = `max(3, ceil(S / 2))`; host may choose 3, 5 or Unlimited |
| Cooldown after a failed Submit | Room-wide; 10 s after the first failure, doubling per further failure, capped at 60 s |
| Concurrency | At most one in-flight Submit per room |

- The server reserves one unit of budget when it accepts a Submit and refunds it if the job ends in an infrastructure error. Rejected requests (stale version, cooldown, no budget left, not the writer) and infrastructure errors use no budget and start no cooldown.
- The cooldown does not pause the game clock. Everyone sees it; the Submit button shows the remaining wait.
- When the budget is used up, the team can still Run locally and relies on final judging, which never uses budget.
- The top bar shows Submits left. Results show Submits used, failed Submits and the turn whose Submit won, if any.
- Budget and cooldown values are server configuration validated at startup; clients cannot change them. Tune them in playtests.

## 4. UX, screens, and visual direction

### 4.1 Design language

Desktop-first, dark IDE-inspired design with game-like polish, crisp typography and restrained animation. The selected visual direction is **Relay Track** ([design canvas](https://claude.ai/artifact/AhrmGcedJoEwfjhBu2JSmc)):

- **Ground and type.** Black ground (pure black by default; a slightly lifted near-black is an allowed variant) with neutral raised panels. Barlow for interface text, Barlow Condensed for the wordmark, room code, timer and other numbers, JetBrains Mono for code.
- **Signature element.** The relay track: every scheduled turn drawn as a lane segment grouped by round, with completed, current and upcoming states and an amber hatched exchange zone over the last 10 seconds of a turn. It appears in the game top bar, the lobby schedule preview, the results summary and the home page hero.
- **Primary actions** that are not about the baton (Create a room, Start game, Play again) use a neutral light button. Green fill is reserved for `Pass baton`.

Status colors carry meaning and appear wherever that meaning applies, including the home page and lobby:

| Color | Meaning | Examples |
| --- | --- | --- |
| Green | You can act now | Your turn (editor perimeter, your lane, timer), `Pass baton`, ready players, passed tests, a solved game |
| Amber | Soon, or waiting on someone | Exchange zone and the last 10 seconds, next-up notice, not-ready players, what blocks the start |
| Red | Failed or error | Failed tests and Submits, errors, connection problems |
| Neutral | Everything else | Other players' turns, completed and upcoming lanes, waiting states |

On viewers' screens the active writer's lane and caret are neutral, never green; green marks only the viewer's own turn. Red is never used for normal waiting. Provide text and icon equivalents for every color-coded state, keyboard accessibility, focus rings, and reduced-motion support. Use English UI for MVP. Do not require fullscreen or block the actual computer screen; only the game's editor and edit actions are locked.

### 4.2 Home (`/`)

- Coding Relay wordmark and tagline `Write. Pass. Solve.`
- Short explanation: `One problem. One editor. Multiple minds.`
- Primary actions: Create Room and Join Room. Nickname and room code inputs, loading states, field validation and meaningful errors.
- Brief how-to-play and mode descriptions. Avoid account gates, long marketing pages or fake social proof.

### 4.3 Lobby (`/room/[code]`)

- Room code and copyable invite link; roster with initials/avatar, host badge, online state and ready status.
- Host settings panel; non-host sees read-only settings. Clearly indicate who can start and what is missing. Host controls to remove a member (with confirmation) and to lock or unlock the room.
- Ready / Start Game buttons, leave action, and lobby chat in both modes (Silent rules start with planning; Section 3.4).
- Derived schedule preview: scheduled turns `S`, turns per player, maximum coding time and Submit budget for the current roster and settings.
- The room route renders lobby, planning, active game and results according to the authoritative state. Refresh or direct invite URL must resolve correctly.

### 4.4 Game workspace

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ Coding Relay / A8K2Q7  CLASSIC  TURN 6/10 · ROUND 2/3   YOUR TURN 00:42 │
│ [A ✓] ───── [B ACTIVE] ───── [C NEXT] ───── [D WAITING]     SUBMITS 4/5 │
├──────────────────────┬───────────────────────────────┬──────────────────┤
│ Problem              │ solution.py       UNLOCKED    │ Team chat        │
│ Difficulty / tags    │ ╔═══════════════════════════╗ │ (Classic only)   │
│ Statement            │ ║ 1  def solve(nums):       ║ │ Alex: use a map  │
│ Examples             │ ║ 2      seen = {}          ║ │                  │
│ Constraints          │ ║ 3                         ║ │ [Message...]     │
│                      │ ╚═══════════════════════════╝ │                  │
│                      │ [Run local] [Submit] [Pass →] │                  │
├──────────────────────┴───────────────────────────────┴──────────────────┤
│ Local run (only you): 2/3 public passed   Submit #2 (team): 7/10 failed │
└─────────────────────────────────────────────────────────────────────────┘
```

- Top bar: room code, mode, turn `k/S` and round, active player name, countdown and progress bar, Submits left and any Submit cooldown. Roster clearly differentiates current writer, next player, players who completed their turn this round and disconnected players.
- Main area: problem description, examples, constraints and starter signature on the left (~30%); Monaco editor in center (primary flexible area); optional collapsible chat to the right. In Silent, reclaim chat space for editor. Bottom panel shows this player's local Run results (labeled as private to them), the team's Submit status and results, and bounded stdout/errors.
- Local active state: thin bright green perimeter around workspace/editor with a restrained glow and an accessible `YOUR TURN — You can edit` label. On handoff, briefly pulse the border and animate baton movement across roster. At 10 seconds or less, add amber timer warning; keep green edit-authority indicator. Optional sound effects with mute control can follow after core UI.
- Waiting state: visible `READ ONLY — {name} is coding`, lock icon, muted border, the writer's lane drawn neutral (Section 4.1), no editable input and no active Submit/Pass buttons. `Run local` stays available (Section 10.5). Others still see code updates; no masking unless future Blind Relay mode.
- Writer presence: viewers see the active writer's caret and selection, labeled with the writer's name and updated live. This is ephemeral and never persisted. `Follow writer` is on by default and keeps the writer's caret in view; manual scrolling pauses following and shows a `Resume following` control. Viewers' own cursors are never broadcast. On handoff, place the new writer's caret where the previous writer's caret was.
- Next-up heads-up: the next eligible player (disconnected players are skipped) sees a persistent `NEXT` marker in the roster and a `You're up next` notice 10 seconds before a scheduled deadline, with an optional sound that has a mute control. An early pass gives no advance notice; the handoff animation is the signal.
- Reconnecting / resyncing state: lock editor immediately, show banner, do not grant local edits until an authoritative snapshot is confirmed.
- End-game vote: an `End game` action in a menu (not next to Pass); an open proposal shows a banner to everyone with Yes/No, the vote count and the time left.
- Same identity in two tabs: the newest tab takes over; the older tab locks and shows `Open in another tab` with a `Use here` button.
- Use Monaco `readOnly`, disable misleading edit commands, preserve viewport on remote updates, avoid echoing server updates as local edits. Basic syntax highlighting, indentation, bracket matching, undo within the player's current turn; no AI completions. Prevent undo history from reverting another player's work across handoffs.
- Support desktop split panes and compact layouts at smaller widths; no horizontal page overflow. Mobile users may join/view with usable controls; optimal mobile coding is not a release goal.

### 4.5 Results

Show `Solved!`, `Not solved`, `Abandoned`, `Ended by vote`, or `Judge unavailable` as appropriate. Players who left mid-game are marked `left`. Display final verdict, passed/total required cases if available, server-measured elapsed coding/match time, turns used out of `S`, Submits used / budget and failed Submits, the turn whose Submit won (if any), per-player participation, final code with copy action, and a turn-by-turn summary (time used, reason for end, snapshot/diff). If an in-game Submit won, the final code is the winning version; edits made after it appear in the turn history marked `after solve`. Local Run results are not part of results; show only server-judged Submit and final verdicts. Never expose hidden test contents.

Retain snapshots at turn boundaries so future replay can be built without reworking core event capture. Do not equate lines added with skill or contribution; no MVP individual leaderboard. Rematch stays in the same room with a new game; Home leaves the room.

## 5. Recommended stack and deployment strategy

| Layer | Selected MVP technology | Purpose |
| --- | --- | --- |
| Web application | Next.js App Router, React, TypeScript, deployed on Vercel | UI and static assets only; no game API, no secrets |
| UI | Tailwind CSS, shadcn/ui, Motion (optional) | Accessible UI and handoff effects |
| Code editor | `monaco-editor` / `@monaco-editor/react` | VS Code-style editor |
| Client state | Zustand or equivalent small typed store | Authoritative snapshots and local drafts |
| Realtime | Native browser WebSocket + Node `ws` | Bidirectional room protocol |
| Game server | Long-running Node.js (current LTS) service on Render; `ws` attached to a Node HTTP server | Room HTTP API, WebSocket, auth, turn engine with real timers, judge orchestration |
| Runtime validation | Zod | Validate every HTTP / WebSocket payload |
| State store | Authoritative state in game-server memory; Render Key Value (Redis-compatible) in the same region, `ioredis` | Fenced write-through room snapshots, room-code reservation, leader lease |
| Code execution | Managed/private Judge0-compatible API; Pyodide in a browser Web Worker | Server judge for Submit and final judging; local public-case Run |
| Testing | Vitest, Playwright, local Redis | Domain, integration, multi-browser tests |
| Tooling | pnpm workspaces, ESLint, Prettier, strict TypeScript | Reproducible builds |

### 5.1 Why WebSocket, and why native `ws` first?

WebSocket provides bidirectional low-latency code, chat and baton updates. Socket.IO was an initial candidate and remains an acceptable alternative, but we choose native WebSocket (`ws`) as the MVP default: with one long-running game server there is no cross-instance delivery to solve, and the protocol stays small. Reconnect, acknowledgement, validation and room routing are explicit responsibilities of our protocol. Do not implement both transports. A switch to Socket.IO is acceptable only after a deployment proof and a documented reason in `docs/DECISIONS.md`. Since only one writer is permitted, CRDT/OT/Yjs is unnecessary; versioned edit operations from the single writer plus full snapshots for recovery suffice (Section 8.4).

### 5.2 Vercel web app + Render game server

```mermaid
flowchart TD
    A[Player A browser] -->|HTTPS| W[Vercel: Next.js UI and static assets]
    A -->|HTTPS + WSS| S[Render: Node.js game server, single leader]
    B[Player B browser] -->|HTTPS + WSS| S
    C[Player C browser] -->|HTTPS + WSS| S
    A -.->|Local Run| P[Pyodide Web Worker in each browser]
    S --> G[Game engine: in-memory authoritative rooms, real timers]
    G -->|Fenced write-through snapshots| R[(Render Key Value: snapshots, room codes, leader lease)]
    G -->|Server-only API requests| J[Isolated Judge0 service]
    J -->|Verdicts| G
```

- **Vercel** serves only the Next.js UI and static assets, including the self-hosted Pyodide files. It holds no game state, no game API routes and no secrets.
- **Render** runs one web service: the game server. It owns the room HTTP API, the WebSocket endpoint, the turn engine, judge orchestration and the private problem bank. It runs exactly one instance (fixed instance count of 1, autoscaling off). Room state lives in memory and is authoritative; each room's deadlines are real server timers.
- **Redis** is the durability layer, not a message bus. Every accepted mutation is persisted as a fenced write before it is acknowledged or broadcast (Section 8.5). After a crash, restart or deploy, the next instance reloads rooms from Redis, so an acknowledged edit is never lost.
- **Judge0** runs as an external isolated service (managed provider or independently hosted sandbox). The game server never executes submitted code.
- Render facts checked on December 11, 2026 (recheck at implementation time):
  - Web services accept WebSocket connections with no platform maximum duration, but connections close when the instance is replaced.
  - Zero-downtime deploys start the new instance first and keep the old one serving until the new one passes health checks. Render sends SIGTERM to the old process 60 seconds later, then SIGKILL after a configurable shutdown delay (default 30 s, maximum 300 s). Two instances therefore overlap during every deploy, which is why leadership is fenced (Section 8.5).
  - Free web services spin down after 15 minutes without traffic (about one minute to start again) and may restart at any time. Free Key Value instances do not persist data to disk. Use free tiers only for development or previews. A private beta needs a paid web service instance and a persistent Key Value instance; both require the project owner's approval (Section 0).
  - Key Value offers an internal URL for services in the same region. Place the game server, Key Value and, where possible, the judge in the same region, and connect over the internal URL.
- **Why not Vercel Functions for the game server.** Vercel WebSocket support has been generally available since October 20, 2026, but every connection closes when the function reaches its maximum duration (300 s on Hobby, 800 s on Pro as checked on December 11, 2026). A default 10-minute match would force mid-game reconnects, and without a durable timer the design needed cross-instance streams, CAS retries and lazy deadline reconciliation. A single long-running server removes that machinery. Record this decision in `docs/DECISIONS.md`.
- Scaling beyond one game-server instance is Future work (shard rooms by room code with sticky routing). Measure first (Section 14.3).
- Do not assume any free tier is sufficient; check instance CPU/memory, Key Value memory and connection limits, judge capacity and billing in the chosen accounts.

## 6. Repository structure

Use a pnpm workspace with two deployable apps (Vercel web app, Render game server) and shared packages, so protocol schemas and pure game rules have exactly one implementation.

```text
coding-relay/
├── SPEC.md
├── README.md
├── AGENTS.md
├── .env.example
├── package.json
├── pnpm-workspace.yaml
├── pnpm-lock.yaml
├── render.yaml                  # Render blueprint: game server + Key Value (no secrets)
├── docs/
│   ├── ARCHITECTURE.md
│   ├── DECISIONS.md
│   └── PLAYTESTS.md             # playtest findings (Section 17)
├── apps/
│   ├── web/                     # Next.js on Vercel (UI only)
│   │   ├── src/app/             # page.tsx, room/[code]/page.tsx
│   │   ├── src/components/      # home, lobby, game, editor, results
│   │   ├── src/client/          # socket lifecycle, state, editor adapter, op batching
│   │   ├── src/local-run/       # Pyodide worker and runner
│   │   └── public/pyodide/      # pinned, self-hosted Pyodide assets
│   └── server/                  # Node.js game server on Render
│       └── src/
│           ├── http/            # room HTTP API, health check
│           ├── realtime/        # ws handlers, connection registry
│           ├── rooms/           # in-memory room registry, per-room queues and timers
│           ├── persistence/     # fenced Redis snapshots, leader lease, recovery
│           ├── auth/
│           ├── judge/
│           └── problems/        # private tests and public projection
├── packages/
│   ├── shared/                  # protocol, Zod schemas, public types, checksum, result comparison
│   ├── domain/                  # pure deterministic game rules
│   └── harness/                 # Python harness used by both local Run and the judge
├── scripts/
└── tests/
    ├── unit/
    ├── integration/
    └── e2e/
```

Repository may start private. All hidden tests and reference solutions remain server-only and must not be included in client bundles or public API responses. If the repository later becomes public, source-committed tests are no longer secret; move private evaluation data to restricted server-side storage before publishing. Private problem data lives only in `apps/server`; `apps/web` must not import from it (enforce with lint rules or TypeScript project references).

## 7. Authoritative state and game engine

Use pure transition functions that accept state, authenticated actor, validated command, and server time and return new state plus events/side effects. Keep external calls outside the domain engine. Use server timestamps in milliseconds, not client-supplied time.

Representative public state types (implementation may refine without changing semantics):

```ts
type RoomMode = 'classic' | 'silent';
type Phase = 'lobby' | 'planning' | 'playing' | 'judging'
  | 'won' | 'lost' | 'judge_error' | 'abandoned';
interface Player {
  id: string;
  nickname: string;
  joinedAt: number;
  connected: boolean;
  ready: boolean;
  left: boolean;            // explicitly left during the current game
}
interface RoomSettings {
  capacity: number;
  mode: RoomMode;
  language: 'python3';
  difficulty: 'easy' | 'medium' | 'hard';
  problemId: string | null;
  planningSeconds: 0 | 30 | 60;
  turnSeconds: 30 | 60 | 90 | 120;
  matchMinutes: 6 | 10 | 15;
  submitBudget: 'auto' | 3 | 5 | 'unlimited';
  order: 'join' | 'random';
}
interface RoomState {
  roomId: string;
  roomCode: string;
  gameId: string | null;
  phase: Phase;
  hostId: string;
  locked: boolean;          // lobby only; no new joins
  players: Player[];
  settings: RoomSettings;
  problemId: string | null;
  roster: string[];          // frozen at start
  activePlayerId: string | null;
  turnId: number;           // strictly increasing within game
  turnIndex: number;        // 0-based scheduled slot
  scheduledTurns: number;   // S, derived at start (Section 3.1)
  turnStartedAt: number | null;
  turnEndsAt: number | null;
  planningEndsAt: number | null;
  code: string;
  codeVersion: number;
  codeChecksum: string;     // Section 8.4
  finalCodeVersion: number | null;   // frozen or winning version
  submitsUsed: number;
  submitBudget: number | null;       // resolved at start; null = unlimited
  submitCooldownEndsAt: number | null;
  endVote: { proposerId: string; yes: string[]; no: string[]; endsAt: number } | null;
  endReason: 'solved' | 'failed' | 'vote' | 'all_absent' | null;
  playedProblemIds: string[];        // random selection avoids repeats
  roomRevision: number;     // monotonic across rematches
  startedAt: number | null;
  finishedAt: number | null;
}
```

Separate private state includes credential hashes, connection presence, judge job state and provider tokens, private cases, recent command IDs for deduplication, the persistence epoch and internal metadata. Serialize a deliberate public projection; never blindly broadcast the internal room object or its Redis snapshot.

### 7.1 Invariants

- Exactly one valid writer during a live turn; zero writers in all other phases and after deadline.
- Only the server transitions phases, advances turns, validates deadlines, and decides verdicts.
- Every accepted code operation batch increments `codeVersion` once; every accepted visible state mutation increments `roomRevision`. Duplicates do not reapply.
- A mutation is acknowledged or broadcast only after its fenced snapshot write has succeeded (Section 8.5).
- Only the current leader instance (holding the latest persistence epoch) accepts commands, runs room timers or writes state. An instance that loses leadership stops serving at once.
- Any edit, Submit or Pass must match authenticated room membership, current game, current turn, and active player. Check deadline using server time. Code-changing operations also check base version.
- Commands for one room run strictly one at a time through a per-room queue, so two simultaneous timeout/pass commands cannot advance two turns. Stale game/turn IDs are rejected, even if the same player becomes active again.
- A Submit verdict applies only to the game that accepted it. Once a game is terminal, later verdicts are informational.
- No client controls another player's permissions by sending claimed role, player ID, or timer values.
- Finished/abandoned games are immutable except explicitly permitted retry/rematch actions.

## 8. Realtime protocol and consistency

Use JSON envelopes, schema-validated, with `protocolVersion: 1`, `type`, `requestId` for commands, `roomCode`, and `gameId` / `turnId` / `baseCodeVersion` where applicable. Actor identity comes from the authenticated session, not payload. Server events carry `roomRevision`, `serverTime`, and applicable `gameId`. Use stable error codes and human-readable UI messages.

### 8.1 HTTP endpoints (game server, suggested contract)

| Endpoint | Purpose |
| --- | --- |
| `POST /rooms` | Create room, validate nickname/settings, return identity + snapshot |
| `POST /rooms/[code]/join` | Join lobby or restore valid existing identity |
| `GET /rooms/[code]` | Authenticated public snapshot / resync |
| `GET /problems` | Public problem catalog metadata only |
| `GET /ws` | WebSocket upgrade; the first frame authenticates and binds the session |
| `GET /healthz` | Render health check: process up and Redis reachable |

All endpoints live on the game server's origin. The web app calls them cross-origin under an explicit CORS allowlist, with a bearer credential and no cookies (Section 11). No hidden tests or provider tokens in HTTP responses. Endpoints that mutate state must use the same command service and authorization rules as WebSocket handlers. An instance that is not the leader rejects commands and socket binds with a retryable error.

### 8.2 Client → server messages

| Event | Required payload / behavior |
| --- | --- |
| `room:bind` | Room code, session proof, last known revision; restore identity |
| `room:settings` | Validated settings; lobby host only |
| `player:ready` | Boolean readiness |
| `room:leave` | Explicit exit |
| `room:kick` | Host only, lobby only; target player ID |
| `room:lock` | Host only, lobby only; boolean |
| `game:start` | Host-only, checks readiness and roster |
| `code:ops` | `gameId`, `turnId`, `baseCodeVersion`, ordered `ops`, resulting `checksum` (Section 8.4) |
| `cursor:update` | Active writer only: `gameId`, `turnId`, `codeVersion`, caret and selection offsets; ephemeral, at most 10/s, dropped if stale |
| `turn:pass` | `gameId`, `turnId`, `baseCodeVersion`, optional final pending `ops` and `checksum`; atomic handoff |
| `chat:message` | Plain text; rejected while Silent rules apply (Section 3.4); length/rate limited |
| `code:submit` | Game/turn and acknowledged code version; active writer only; budget and cooldown checked (Section 3.6) |
| `judge:retry` | Host or connected member, final judge-error phase only; frozen version |
| `game:end-vote` | Roster member, `planning`/`playing` only: `propose`, or `yes`/`no` on the open proposal (Section 3.5) |
| `game:rematch` | Current game ID; host only; `won`, `lost`, `judge_error` or `abandoned` |
| `room:resync` | Last known revision |
| `ping` | Clock offset measurement (presence uses WebSocket ping/pong) |

Local Run has no server message: it runs entirely in the browser (Section 10.5).

### 8.3 Server → client messages

| Event | Behavior |
| --- | --- |
| `room:state` | Complete public snapshot; initial join/reconnect/resync |
| `room:patch` | Revisioned roster/settings/phase/lock/Submit-budget/end-vote change |
| `code:sync` | Full canonical code, version and checksum; on bind, resync, turn change and freeze |
| `code:delta` | `fromVersion`, `toVersion`, ops and checksum; broadcast to the room including the writer |
| `cursor:sync` | Active writer's caret and selection for viewers; never persisted |
| `turn:change` | New writer, next eligible player, round, turn ID, deadline and authoritative code version |
| `chat:message` | Server-attributed sanitized plain text |
| `judge:result` | Sanitized Submit/final job status and results, evaluated version, public case details when permitted, remaining Submit budget and cooldown |
| `game:finish` | Terminal phase, final metrics and result summary |
| `ack` / `error` | Command request ID, status, canonical revision/version/checksum as applicable |
| `pong` | Server timestamp / clock offset support |

Example:

```json
{
  "protocolVersion": 1,
  "type": "code:ops",
  "requestId": "b837-ops-12",
  "roomCode": "A8K2Q7",
  "gameId": "game_123",
  "turnId": 2,
  "baseCodeVersion": 11,
  "ops": [{ "at": 17, "delete": 0, "insert": "    return sum(nums)\n" }],
  "checksum": "9f3a61c2"
}
```

### 8.4 Edit operations, checksums and atomic handoff

The canonical code is a single string (MVP limit 32 KiB UTF-8). Because exactly one player writes at a time, the writer's edits form one linear history and need no OT or CRDT.

- **Operations.** The client converts editor change events into ordered operations `{ at, delete, insert }`. `at` is an offset in UTF-16 code units into the document as it stands when that operation is applied; operations in a batch apply in sequence. Coalesce operations approximately every 100–200 ms into one batch, and keep at most one unacknowledged batch in flight per client. Cover the conversion from editor events with tests: multi-cursor edits, paste, undo/redo, IME input, line endings.
- **Server apply.** The server accepts a batch only from the active writer for the current game and turn, before the deadline, when `baseCodeVersion` equals the current version. It applies the operations, enforces the size limit, compares the client's checksum with its own, increments `codeVersion` once, persists (Section 8.5), then ACKs the writer with the new version and checksum and broadcasts `code:delta`. A checksum mismatch rejects the batch and sends the writer a full `code:sync`.
- **Viewers.** A viewer applies `code:delta` only if its local version equals `fromVersion` and the resulting checksum matches; otherwise it sends `room:resync` and replaces its buffer with the `code:sync` snapshot. Apply remote changes as editor edits rather than replacing the whole buffer, so viewers keep their scroll position and selection, and never treat them as local edits.
- **Writer.** Keep the acknowledged version and the pending local draft separate; never overwrite newer local keystrokes with an older acknowledgement. After an ACK, send the pending operations against the new version.
- **Checksum.** A fast non-cryptographic hash (for example 32-bit FNV-1a over the UTF-16 code units, hex encoded), implemented once in `packages/shared` and used by client and server.
- **Snapshots.** Full `code:sync` snapshots are sent on bind, resync, turn change and when code freezes. Redis stores full code, not operations.

For Pass, flush any in-flight batch, then send the remaining pending operations with the expected base version in one atomic `turn:pass`. Lock editing when handoff starts; the server checks current authority and deadline, applies the optional final operations, records the turn, and transfers the baton in one step. If stale, resync and retry only while the same turn is valid. For Submit, flush and wait for the ACK first. At automatic expiration, the last server-acknowledged version before the deadline is the canonical solution. Reject late edits; warn before expiry and flush frequently to minimize loss. A reconnect may recover a local draft only if the same game, turn, writer and base version remain valid; otherwise offer a local copy without merging it into shared code.

### 8.5 Persistence, leadership and recovery

The game server keeps one in-memory object per active room; it is the only place commands are applied. Redis is the durability layer, not a message bus.

- **Write-through snapshots.** After applying a command in memory, persist the room's private state, including code, with one fenced write before sending the ACK or broadcasting: a Lua script checks that the writer's epoch is still current, then writes. If the write fails, roll back the in-memory change, reject the command, lock editing and show an outage banner; never accept edits that are not durable. Each room's commands run strictly in order through its queue, so persistence cannot reorder them. Ephemeral data (writer caret, connection presence, rate-limit counters) is not persisted.
- **Leader lease and fencing.** One key holds the current leader epoch (a monotonically increasing integer), the leader's instance ID and its lease expiry. A starting instance becomes leader by incrementing the epoch once it has booted and is ready to serve. The leader renews its lease about every 2 seconds. An instance that sees a newer epoch, on renewal or through a rejected fenced write, stops accepting commands, cancels its timers and closes its sockets with an application close code that tells clients to reconnect. This keeps Render's deploy overlap, when two instances are alive at once, from ever producing two writers. Until traffic moves to the new instance, the old one answers binds and commands with a retryable error and clients back off and retry.
- **Recovery.** A new leader loads every room listed in the active-rooms index, rebuilds timers from the stored absolute deadlines, and resumes pending judge jobs from their stored provider tokens. Server downtime does not consume player time: if the previous leader's last lease renewal is more than 3 seconds old, shift all live deadlines forward by that gap. Clients reconnect with backoff and jitter, rebind and receive a full snapshot.
- **Graceful shutdown.** On SIGTERM, a leader stops accepting commands, waits for in-flight writes, releases its lease and closes sockets with close code 1012 (service restart). Render's default 30-second shutdown delay is ample for this.
- **Fan-out** is in-process: a room object broadcasts to its own connections. There are no cross-instance streams, subscription cursors or event replay. Server events still carry `roomRevision`; a client that sees a gap sends `room:resync`.
- In-memory-only storage may exist as an explicit local/test mode and for the M4 playtest on staging, where the UI shows `Playtest build: progress may be lost on restart`; production must never fall back to it silently. Fail closed rather than accept diverging or non-durable code.
- Expected deploy impact: connected players see a brief reconnect (target under 5 seconds). Avoid deploying during scheduled playtests.

## 9. Time, presence and recovery

The server stores absolute `turnEndsAt` and `planningEndsAt` and schedules one real timer per room for the next deadline. Clients display remaining time using their local clock plus an estimated server offset, updated by ping/pong, and lock locally at zero. Clients cannot extend a turn by changing their clock or suspending a tab.

Before applying any command, the server re-checks the deadline against server time, so a command racing the timer is rejected once the deadline has passed even if the timer callback has not run yet. The timer callback and Pass go through the same per-room queue, so only one of them can advance the turn. A manual early pass starts the next slot at the server commit time; a timeout starts it at the previous deadline. After recovery (Section 8.5), rebuild timers from stored deadlines; for slots that ended while the server was down, derive each following deadline from the previous one, skip absent players and stop at the remaining slot count.

Presence target: WebSocket heartbeat every 5–10 seconds, presence considered lost after approximately 15–25 seconds without traffic, explicit close when reliable, reconnect with exponential backoff and jitter (e.g., 0.5 s to 15 s). Presence lives in game-server memory, not Redis. A new socket for a player supersedes the older connection; closing the old connection cannot revoke the new one. Revoke editing while disconnected, resyncing or waiting on stale authority. Resume only after validated current state. Do not write timer ticks to Redis; broadcast absolute deadlines once per transition.

## 10. Problem bank and judge integration

### 10.1 Problem format

Each problem has immutable `id` + `version`, title, original statement, difficulty, tags, input/output contract, constraints, examples, Python function signature, starter code, public cases, hidden cases, comparison policy, private reference solution and resource limits. MVP can use JSON-compatible inputs/outputs (numbers, strings, booleans, arrays, dictionaries) and deterministic functions. Avoid linked-list/tree object serialization until deliberately specified.

```ts
interface TestCase {
  id: string;
  args: unknown[];
  expected: unknown;
}
// Public problem DTO includes public cases (needed for local Run)
// and deliberately excludes hiddenCases and referenceSolution.
```

Initial authoring plan: Pair Sum, Duplicate Finder, Valid Bracket Sequence, Best Contiguous Sum, Merge Intervals, Binary Search, Longest Unique Substring, Product Except Self, Grid Path Count, and Connected Cells. Add Hard challenges only if properly authored/tested. These are suggested topic labels, not copied LeetCode content. Create original descriptions, examples, starter code and tests; do not scrape or reproduce proprietary question banks. Every problem must have a working reference solution and representative edge cases.

### 10.2 Real judge behavior

Use an authenticated Judge0-compatible provider adapter. Resolve the configured Python language ID using provider-supported languages; do not assume a universal numeric ID. The server judge handles Submit and final judging only; public cases are also checked locally (Section 10.5). Server prepares the shared Python harness (`packages/harness`, also used by local Run) that calls the problem function using JSON input and returns a bounded structured answer. Compare actual structured return output against expected values **on the trusted application side**, not an untrusted success flag printed by the player's program. Never send expected outputs to the sandbox.

**One sandbox execution per job.** A Submit or final job runs all of its cases in a single sandbox execution, so it costs one provider call and one queue wait instead of one per case:

- The harness reads the case inputs (no expected outputs) from stdin and, for each case, executes the solution source in a fresh namespace, deep-copies the arguments, calls the function under a per-case time limit, catches exceptions, and prints one structured record per case wrapped in a per-job random delimiter.
- The server accepts exactly one well-formed record per case ID. A missing, duplicate, unknown or oversized record fails that case; a process-level crash, time limit or memory limit fails every case without a record.
- Every record is compared on the trusted side, so user code that tampers with the harness or forges records gains nothing without the right answers. The trade-off is that user code in the execution can read all of that job's inputs; this is acceptable for an entertainment judge, because hidden inputs and outputs are never shown to players.
- If a provider cannot enforce per-case limits inside one execution, or a problem needs stronger isolation, fall back to one execution per case behind the same adapter interface and record the reason in `docs/DECISIONS.md`.

Use exact structural comparison by default, explicitly define order-insensitive or floating-point rules per problem. Submit and final results may show public-case details; for hidden cases they expose only aggregate counts/status, never hidden inputs, expected/actual, raw logs or traceback that might reveal them. Implement the comparison once in `packages/shared` so local Run and the server agree.

This is an entertainment judge, not a formal adversarial examination system. User code necessarily sees the particular input it is executed on; do not claim perfect test secrecy against all side channels. Limit Submits (Section 3.6) and avoid exposing private outputs. Tests validate output correctness within resource limits, not code style or intent.

### 10.3 Job lifecycle and versioning

- Capture immutable `gameId`, `problemVersion`, `codeVersion`, source and scope (`submit` or `final`) when accepting a job. Do not evaluate a moving editor buffer.
- Allow at most one in-flight Submit per room and enforce the Submit budget and cooldown (Section 3.6). Show queued/running status; do not stop the timer.
- The game server owns judge jobs. It dispatches and polls with bounded HTTP requests on real timers, and persists job state and provider submission tokens in the room snapshot (Section 8.5) before and after each provider call, so a new leader can resume polling after a restart. Never expose provider tokens to clients.
- Deduplicate by game, version and scope; only the current leader dispatches, polls or applies results (Section 8.5). If an external provider times out after possibly accepting a request and offers no idempotency guarantee, bounded retry may duplicate sandbox executions; it must never duplicate game effects. Cap retries and record uncertain provider outcomes. Final judging has priority over a queued Submit; a Submit already running may finish and can still win (Section 3.3). Results are never applied to another game.
- A failed Submit allows another try within budget and cooldown. A passing Submit ends the game if it was accepted during `playing` of the current game, even if the code has changed since (Section 3.3); the final job applies only to the frozen version. Final infrastructure failure enters `judge_error`, offering bounded retry without editing. Wrong answer, compilation/syntax error, runtime error, time or memory limit exceeded are solution outcomes; provider outage, malformed provider response and transport timeout are infrastructure errors, not losses.
- Default targets: 2 seconds per case (enforced by the harness); per execution, wall time 20 seconds, memory 128 MiB and output 64 KiB, with each case record bounded to 8 KiB. Adjust for provider capabilities/Python overhead and verify enforced limits. Start with 3 public + 5–10 hidden tests per problem. Bound parallelism and total job time (initial target 60 seconds, then retry/error). Do not enable network, extra files, privileged mode or arbitrary compiler/command options from clients.

### 10.4 Sandbox security

Never run submitted code using `eval`, `exec`, `child_process`, local Python subprocesses, or anywhere in the game server or web backend. The only other place player code runs is local Run in players' own browsers (Section 10.5), which is never trusted for verdicts. Application and judge must have distinct trust boundaries. Choose a maintained, patched isolated provider; verify network egress denial, CPU/memory/process/output/time limits, tenant isolation, filesystem restrictions and cleanup. Never send application secrets to user code. A code harness is not a sandbox. Block public launch until the provider and abuse limits are configured and validated. Do not use an unauthenticated demonstration judge as production infrastructure.

### 10.5 Local Run (browser)

Run executes the problem's public cases in the player's own browser with Pyodide (Python compiled to WebAssembly). It uses no judge capacity, returns quickly once Python has loaded, and gives waiting players something useful to do.

- **Who and what.** Any room member can Run during `playing`. The active writer runs their latest local draft; viewers run the latest acknowledged code they have. Run starts only from an explicit click; never execute a teammate's code automatically.
- **Private results.** Results (pass/fail per public case, expected/actual, bounded stdout/stderr, traceback) appear only in that player's console, labeled `Local run (only you)`. They are never sent to the server or other players and never change game state. Submit and final judging remain the only verdicts that count.
- **Parity with the judge.** Use the same harness (`packages/harness`, same per-case fresh namespace and record format) and the same comparison code (`packages/shared`) as the server judge. Pin one Pyodide version and choose the judge's Python version as close to it as the provider allows; document known differences. When local and server verdicts disagree, the server wins.
- **Isolation.** Run Pyodide in a dedicated Web Worker that receives only the source and the public cases; session credentials, room state and sockets never enter the worker. Serve the worker script with its own restrictive CSP so a teammate's code cannot make network requests from another player's browser (for example, `connect-src` limited to the Pyodide asset path), while still allowing WebAssembly compilation (verify the exact directive, such as `wasm-unsafe-eval`). Add a test that user code cannot reach the network from local Run.
- **Limits.** Per-case timeout (e.g. 2 s), total Run timeout (e.g. 10 s) and bounded output (e.g. 8 KiB). The worker reports each case as it finishes and the main thread enforces the timeouts; a timeout ends the whole Run (remaining cases show `not run`). On timeout, terminate the worker and start a fresh one, showing `Restarting Python…` while it reloads. Pyodide's interrupt API needs `SharedArrayBuffer`, which requires cross-origin isolation headers; MVP does not depend on it.
- **Loading.** Self-host the pinned Pyodide assets on Vercel with long-lived cache headers. Start loading in the background when the game enters `planning`, show progress, and keep `Run local` disabled with a clear label until ready. If Pyodide cannot load (unsupported browser, low memory), show `Local Run unavailable`; Submit still works.
- **Standard library only.** Do not install packages that user code imports; the judge offers only the standard library, and local Run must match.

## 11. Identity, security, abuse and privacy

- Use high-entropy cryptographic guest session tokens separate from short room codes; bind credentials to room/player, store token hashes server-side, use HTTPS/WSS and expiry. A room code permits an authorized lobby join, not player impersonation. The game server runs on a different origin from the web app, so do not use cookies. Store the opaque credential in `localStorage` under a key that includes the room code, and send it in the first authenticated WS frame and in the HTTP `Authorization` header, never in query strings. Because it survives closing the tab or restarting the browser, a player who closes the tab by mistake can reopen the invite link and reclaim their slot, even mid-game. Opening the room in a second tab of the same browser reuses the identity; the newest connection takes over (Section 4.4). The join form offers `Join as a new player`, which keeps a separate identity in that tab only (`sessionStorage`), so one browser can still simulate several players for testing; separate browser profiles or Playwright contexts also work. Clear the stored credential on explicit leave, removal, or room expiry, and expire it server-side with the room. Protect against XSS; never store tokens in logs or shared snapshots.
- Validate the WebSocket `Origin` header and configure HTTP CORS against an explicit per-environment allowlist of web-app origins (production allows only the production web origin). Authenticate sockets before binding them to a room, validate room membership on every command, and close unauthenticated sockets quickly. Because no cookies are used, there is no ambient-credential CSRF; still validate Origin. Reject unknown event types, malformed payloads and oversized frames.
- Rate-limit room creation, code guessing/join, chat and edits by session and appropriate IP signals (counters in game-server memory); Submits are limited by budget and cooldown (Section 3.6). Initial limits: 10 room creates / IP / 10 min; 20 join attempts / IP / min; 10 code operation batches / player / sec with small burst; 10 writer caret updates / sec (excess dropped); 5 chat messages / 10 sec; nickname 1–24 chars; message 500 chars; source 32 KiB; WS frame 64 KiB. Make limits configurable and avoid exposing existence/identity information unnecessarily.
- Generate random six-character room code from an unambiguous alphabet, atomically reserve with collision retry. No public room listing. Prevent over-capacity and join-after-start races.
- Render chat, nicknames, output and problem text safely (no arbitrary HTML). Sanitize markdown if supported; apply CSP compatible with Monaco workers and the Pyodide worker (Section 10.5) and test it. Use `server-only` boundaries for secrets and private data.
- Store only necessary temporary guest data, match code, chat and results; do not log source, chat, test data or auth credentials. Make retention policy visible. Guest data expires according to room TTL; no permanent analytics of personal content. No exam-surveillance or anti-cheat claims.
- Monitor aggregate metrics: active rooms/connections, edit latency, snapshot write latency and failures, leader changes, revision gaps and checksum mismatches, rejected stale commands, reconnections, judge latency/errors, Submit budget exhaustion, local-Run load failures, Redis errors and rate-limit events. Report only aggregate counts from browsers; never collect players' code. Use structured, redacted logs and request IDs.

## 12. Storage model

Redis holds durable snapshots, not live traffic. Example key patterns (prefix every key with the deployment namespace; one Redis instance needs no cluster hash tags):

| Key | Contents |
| --- | --- |
| `cr:{ns}:leader` | Leader epoch, instance ID, lease expiry and last renewal time |
| `cr:{ns}:rooms:active` | Index of non-terminal room IDs, used for recovery |
| `cr:{ns}:room:{roomId}` | Fenced private room snapshot: state, current code and checksum, credential hashes, recent command IDs, Submit and judge job state with provider tokens; rewritten on every accepted mutation |
| `cr:{ns}:room:{roomId}:turns` | Turn-boundary code snapshots and participation records; appended once per turn |
| `cr:{ns}:room:{roomId}:chat` | Bounded chat history |
| `cr:{ns}:code:{code}` | Room ID lookup, atomically reserved |

Write the per-room keys in the same fenced Lua script so a room never has a partial snapshot. Keep the frequently rewritten room key small (current code is at most 32 KiB); turn snapshots and chat live in separate keys so a keystroke batch does not rewrite them. Keep credentials and private tests out of client-facing projections. Apply consistent TTLs to related keys and clean abandoned state. Limit chat history (e.g., 100 messages), judge records and code snapshots; at most 30 scheduled turn snapshots (Section 3.1). Reconcile lookup expiry with state expiry. Store no permanent PostgreSQL database for MVP. Supabase may be introduced for users/history/rankings later. Redis is not optional in production; use a persistent (paid) Key Value instance for the beta, because free instances lose data on restart.

## 13. Configuration, local development and deployment

Provide `.env.example` with placeholders, never real values:

```dotenv
# apps/web (Vercel): public, non-secret
NEXT_PUBLIC_GAME_SERVER_URL=http://localhost:4000

# apps/server (Render): server-only
PORT=4000
ALLOWED_ORIGINS=http://localhost:3000
REDIS_URL=redis://localhost:6379
REDIS_NAMESPACE=coding-relay-dev
JUDGE0_BASE_URL=
JUDGE0_API_KEY=
JUDGE0_AUTH_HEADER=X-Auth-Token
JUDGE0_PYTHON_LANGUAGE_ID=
# Provider-specific headers/config may be required; document them.
```

The web app derives the `wss://` endpoint from `NEXT_PUBLIC_GAME_SERVER_URL`. Separate production, staging and local Redis namespaces and credentials. Vercel preview deployments point to a staging game server (its own Render service and Key Value) and never to production rooms. Production `ALLOWED_ORIGINS` contains only the production web origin; staging may allow the Vercel preview domain pattern. Keep judge credentials on the game server only. Require real storage and judge settings for production readiness.

README must include Node version (current supported LTS, the same on Vercel and Render), pnpm install, local Redis setup (Docker or managed dev instance), environment setup, and commands such as:

```bash
pnpm install
pnpm dev
pnpm lint
pnpm typecheck
pnpm test
pnpm test:e2e
pnpm build
```

`pnpm dev` starts the web app and the game server together for multi-tab play (plain `next dev` is enough, because the web app has no WebSocket endpoint); document the local Redis (Docker) and judge setup. CI may use a clearly identified fake judge for deterministic tests, but include a separate real-provider smoke test.

Deployment checklist: link the GitHub repository to one Vercel project (root `apps/web`) and one Render web service (root `apps/server`, preferably defined in `render.yaml`); fix the Render instance count at 1 with autoscaling off; configure the HTTP health check path `/healthz`; provision a persistent Render Key Value instance in the same region and connect over its internal URL; set server-only env vars on Render and public env vars on Vercel; set up the staging pair for previews; run the build and a two-device smoke test; trigger a deploy and a manual restart during a live match and verify that every player reconnects and no acknowledged edit is lost; test the actual judge before public release. Do not assert a successful deployment until these are performed. Paid Render instances need the project owner's approval.

## 14. Test strategy and acceptance criteria

### 14.1 Automated tests

- Unit (Vitest): deterministic fake clock, all phase transitions, roster order, turn schedule derived from match length (partial last round, `S >= N`), early pass, deadline recovery after downtime, grace expiry, skipped players, host transfer, room settings/readiness, stale/duplicate commands, version conflicts, edit-operation application and checksums, Submit budget/cooldown/refund, early victory by a Submit whose version is no longer current, a pending Submit during final judging, final judge failure/retry, Silent chat rules by phase, end-game vote (majority of connected members, timeout, proposal cooldown), lobby removal and lock, roster excluding members disconnected at start, explicit leave in lobby and in game, rematch from `judge_error` and `abandoned`, and random problem selection without repeats.
- Integration (real Redis, real game-server processes): fenced write-through, and rollback with editing locked when Redis fails; two server instances on the same Redis (the deploy overlap): only the newest epoch accepts commands and the old one disconnects its clients; kill the leader mid-turn and verify the next instance restores rooms, timers, pending judge jobs and every acknowledged edit; deadline shift after downtime; duplicate commands; code operations vs Pass/timeout race; join vs start/room-capacity race; stale session and superseded connection; revision gap or checksum mismatch leading to snapshot resync; TTL behavior; stale judge result; judge harness with forged, duplicate and missing records, per-case timeout inside one execution, and no state carried between cases; private projection and Silent authorization.
- Playwright: independent browser contexts join same room, verify code sync/read-only/green state, writer caret and follow mode, next-up notice, chat modes (including lobby chat in Silent), manual and automatic handoffs, local Run for writer and viewer (passing, failing, infinite loop with worker restart, network access blocked), Submit budget and cooldown UI, refresh/reconnect, closing and reopening the tab restores the player, a second tab with the same identity takes over, `Join as a new player`, host removal and lock, end-game vote, actual rendered result, rematch, invalid code/room errors. Shorten timers only through test fixtures, not unsafe production controls. Test direct crafted unauthorized WS command, not only disabled buttons.
- Real deployment smoke: Vercel web app and Render WSS across separate networks/devices; a deploy and a manual restart during a live match; actual Judge0 correct/incorrect/syntax/timeout Submits. Check that hidden inputs/credentials never appear in browser responses or the web build output.

### 14.2 Release acceptance checklist

- [ ] A user creates a private room and a second user on another computer joins via code or link without an account.
- [ ] 2–6 players can ready/start, settings freeze, one consistent roster and problem are visible.
- [ ] Exactly one writer exists, green perimeter and text indicate local control; read-only players cannot edit through a crafted request.
- [ ] Acknowledged edits reach every room member; another room never receives them.
- [ ] Manual pass commits the latest eligible draft atomically, timeout switches exactly once, expired/stale writes are rejected.
- [ ] All players agree on current turn, active writer and countdown (target within ~1 second on ordinary networks).
- [ ] Viewers see the writer's caret and can follow it; the next player gets a heads-up before a scheduled handoff.
- [ ] Classic chat works; Silent server-rejects chat during planning, playing and judging and allows it in lobby and results. No unsupported anti-cheat promises.
- [ ] Reconnect, including closing and reopening the tab, restores player and code without duplicate roster entries; old sockets and old game/turn events cannot modify new state.
- [ ] Players can end a stuck game by vote, and a judge outage never traps the room (rematch from `judge_error`).
- [ ] Local Run evaluates public cases in the browser for writer and viewers; Submit (within budget and cooldown) and the automatic final judge return real server results; failures are distinguished from infrastructure errors.
- [ ] A passing Submit wins even if the next writer has edited since; final code locks, correct solution wins, failed final solution loses, retry uses the same frozen version, and rematch starts cleanly.
- [ ] A deploy or restart of the game server during a match loses no acknowledged edit and never yields two writers; Redis failure locks editing instead of accepting non-durable edits.
- [ ] At least 10 original, validated problems; no leaked private tests or secrets; resource and abuse limits verified.
- [ ] Lint, typecheck, build, unit/integration/E2E tests pass; README and deployment instructions are accurate.

### 14.3 Performance targets (not guarantees)

Under ordinary same-region conditions, target local typing immediate, committed edit-to-peer display p95 under 500 ms, handoff display p95 under 750 ms, reconnect and snapshot recovery typically within 5 seconds after network is restored. Measure real deployed behavior before claiming these targets. Load-test at least 10 simultaneous six-player rooms on the chosen Render instance before expanding beyond a small beta; report CPU/memory headroom, Redis write latency, bottlenecks and actual provider costs. Keep payloads bounded, coalesce editor writes, and avoid polling every room continuously.

## 15. Development milestones and implementation order

| Milestone | Deliverables | Exit gate |
| --- | --- | --- |
| M0 — Infrastructure proof | pnpm workspace, Next.js web app on Vercel, Node game server on Render, env validation, storage interface with an explicit in-memory mode, minimal two-client WSS demo | Deployed proof across two devices or explicit documented blocker |
| M1 — Multiplayer foundation | Home, lobby (remove/lock), guest identity in `localStorage`, room codes, readiness, typed protocol, Monaco edit-operation sync with checksums | Two independent clients join and see same authoritative code; closing and reopening a tab restores the player |
| M2 — Relay engine | Pure state machine, match-length schedule, atomic baton, green/read-only UX, writer caret and follow mode, next-up notice, modes, end-game vote, reconnect, shared harness and Pyodide local Run | Full multi-round game with one-writer invariants and race tests; local Run works for writer and viewers |
| M3 — Judging and problems | Original bank, private tests, sandbox adapter (one execution per job), Submit budget and cooldown, early win and final verdict, minimal results screen | Real judge correct/incorrect cases, local Run matches the judge on public cases, infrastructure retry works |
| M4 — Playtest gate | Staging deployment (in-memory mode allowed and labeled); 2–3 sessions with 3–6 real players each, covering the comparisons in Section 17; findings in `docs/PLAYTESTS.md` | Findings recorded; the project owner decides whether to proceed, change rules or defaults (recorded in `docs/DECISIONS.md`), or stop before durability and polish |
| M5 — Durability | Fenced write-through snapshots, leader lease, recovery with deadline shift, persisted judge jobs, graceful shutdown | A deploy and a restart mid-match lose no acknowledged edit and never produce two leaders; Redis failure locks editing |
| M6 — Results and polish | Results page, turn summaries, rematch, responsive UI, accessibility, error states | End-to-end acceptance tests, usability test with actual players |
| M7 — Private beta readiness | Vercel and Render config, security tests, logs, rate limits, provider quotas, README | All release checklist items, real two-device test, known limitations recorded |

Build the command pipeline around a `persist` step from M0 (an in-memory implementation until M5), so adding durability does not rework the engine.

Each milestone should have a small reviewable commit sequence. After each, report implemented behavior, tests executed and results, known issues, and next milestone. Do not claim a milestone passed based only on mocked UI or unexecuted tests. Ask the project owner only for genuinely unavailable credentials, paid resources, deployment approval or consequential product changes; use this specification for ordinary decisions.

## 16. Future roadmap (explicitly not MVP)

- **Blind Relay:** waiting players cannot see the current source until they receive the baton. Requires server-side visibility filtering, not CSS masking.
- **Team Battle:** multiple teams solve the same original challenge in separate authoritative editors; compare finish time and valid submissions. Add fairness rules, team isolation and a competitive results screen.
- **Debug Relay:** begin with deliberately broken code and rotate fixes against tests.
- **Human–AI Relay:** AI agent is a turn-bound participant under the same server permissions/deadline; requires budget, prompt-injection isolation and transparent AI identity.
- **Voice chat:** LiveKit or WebRTC with consent/mute controls; disabled in Silent.
- **Code Replay:** timeline of per-turn snapshots/diffs, later finer-grained events, playback and contribution analysis that does not mistake LOC for impact.
- **More languages:** JavaScript, C++, Java, typed per-language harnesses and execution limits.
- **Second theme:** a switchable mono-terminal theme (one monospace family throughout, line-drawn panels, inverse-video baton marker), using the same status colors and layout.
- **Persistence:** Supabase Auth/PostgreSQL for optional accounts, permanent histories, problem packs and rankings; retain Redis for active matches.
- **Scaling out:** shard rooms across several game-server instances by room code with sticky routing.
- Public matchmaking, spectator roles, accessibility improvements for mobile coding, configurable turn strategies and educational experiment tooling.

## 17. Success criteria and product learning

The initial product hypothesis: a small group of students can join a room with little friction, solve a coding problem by rotating the baton, enjoy the social tension and choose to play again. The first playtest is milestone M4 (Section 15), before durability and polish work. Run small consent-based playtests with 2–6 players per room; compare Classic vs Silent, 30 vs 60/90 second turns, 6 vs 10 vs 15 minute matches, whether the Submit budget feels fair, whether planning helps, whether waiting players stay engaged (caret following, local Run), handoff confusion, abandonment and rematch willingness. Record findings in `docs/PLAYTESTS.md`. Track aggregate completion/rematch rates only after deciding retention and analytics scope. Do not optimize rankings or monetization before validating that the relay mechanic is enjoyable.

## 18. References and assumptions

Architecture references checked December 11, 2026; recheck provider-specific APIs, limits and pricing at implementation time:

- Render, [WebSockets on Render](https://render.com/docs/websocket), [Deploys (zero-downtime deploys, shutdown delay)](https://render.com/docs/deploys), [Scaling](https://render.com/docs/scaling), [Health checks](https://render.com/docs/health-checks), [Free instances](https://render.com/docs/free), [Key Value](https://render.com/docs/key-value), [Regions](https://render.com/docs/regions).
- Vercel, [WebSocket support is now generally available (October 20, 2026)](https://vercel.com/changelog/websocket-support-is-now-generally-available) and [WebSocket connections and durable state](https://vercel.com/kb/guide/do-vercel-serverless-functions-support-websocket-connections): evaluated and not chosen for the game server (Section 5.2).
- [Pyodide documentation](https://pyodide.org/en/stable/), including [interrupting execution](https://pyodide.org/en/stable/usage/keyboard-interrupts.html).
- [Judge0 CE API documentation](https://ce.judge0.com/docs) and [Judge0 repository](https://github.com/judge0/judge0).
- [Monaco Editor](https://github.com/microsoft/monaco-editor).

Implementation is not yet started; no Vercel project, Render service, Key Value instance, judge provider, account plan, final domain, or logo is assumed to exist. Coding Relay is the selected product/repository working identity; trademark and domain availability are not verified. A managed judge provider and its security/cost limits must be selected before real public judging. Native WebSocket is the selected implementation path; Socket.IO remains a documented alternative, not a second required dependency.

---

**North star:** Make passing control of the code as satisfying as passing a relay baton. Everything else supports that experience.
