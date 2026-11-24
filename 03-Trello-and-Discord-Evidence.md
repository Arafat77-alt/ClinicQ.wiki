# 3. Trello and Discord Evidence

**Owner:** Fahim (C)  
**Status:** Screenshots pending

This section shows how the team planned work, assigned owners and communicated. All screenshots are taken
from our real Trello board and Discord server. Nothing is staged or recreated.

> **Fahim, before you take screenshots:**
> 1. Move every Trello card to its true status first. The story → PR table in
>    [Section 1.3](01-Software-Requirements-Specification#13-traceability-must-stories-to-pull-requests-and-tests)
>    shows which stories are merged.
> 2. Hide private details: blur phone numbers, emails and anything personal (Windows: Snipping Tool → pen;
>    or crop). Display names and GitHub usernames are fine.
> 3. Save the images in the Wiki's `images/` folder with the file names used below, then replace every
>    ✏️ line with one or two true sentences.
> 4. Delete this box when the page is done.

## 3.1 Tools and how we used them

| Tool | Used for | Link |
|---|---|---|
| Trello | Product backlog and sprint board: one card per user story, confirmation criteria as a checklist, owner shown on the card | ✏️ *board link (or "private board")* |
| Discord | Daily written stand-ups, coordination of shared files and migrations, review requests, help when stuck | ✏️ *server name (no invite link needed)* |
| GitHub | Code, pull requests and reviews, Wiki (this site) | https://github.com/Arafat77-alt/ClinicQ |

Working agreement (from the team's setup guide): every story has a card; the card moves as the work moves;
everyone posts a short written update every day (what I did, what I will do, what is blocking me); shared files
and database migrations are announced in Discord before they are changed.

## 3.2 Trello: sprint task tracking

### Figure 3.1: Whole board, current state

![Figure 3.1: Trello board on 24 November 2026](images/trello-board-full.png)

*Figure 3.1: The ClinicQ Trello board on ✏️ date, after the feature freeze.* ✏️ *Explain the columns (for example
Backlog, Sprint, In Progress, Review, Done), how many story cards are in Done, and that the Done cards match the
merged pull requests in Section 1.3.*

### Figure 3.2: One story card in detail

![Figure 3.2: Story card with checklist](images/trello-card-detail.png)

*Figure 3.2: The card for* ✏️ *story (suggestion: SYS-04 or QUE-03, which you built).* ✏️ *Point out: the story
code in the title, the owner (member avatar), the Given / When / Then checklist ticked off, and the link to
the pull request.*

### Figure 3.3: Task ownership

![Figure 3.3: Cards grouped or filtered by member](images/trello-ownership.png)

*Figure 3.3:* ✏️ *Board filtered by member, or labels per member, showing that each member owns their stories
(A: accounts, booking, schedules; B: OTP rules, check-in, doctor queue, notifications; C: walk-in, emergencies,
printed schedule, visit notes; D: doctor profiles, phone layout, completion, estimate). Check this against the
cards before writing it.*

### Figure 3.4 (optional): Sprint history

![Figure 3.4: Activity or sprint history](images/trello-activity.png)

*Figure 3.4:* ✏️ *Card activity log or a sprint list showing cards moving over time (dates visible).*

## 3.3 Discord: team communication

### Figure 3.5: Channel structure

![Figure 3.5: Discord channels](images/discord-channels.png)

*Figure 3.5:* ✏️ *The server's channel list (for example #general, #standup, #pull-requests). Say in one sentence
what each channel is for.*

### Figure 3.6: Daily stand-up updates

![Figure 3.6: Stand-up messages](images/discord-standup.png)

*Figure 3.6:* ✏️ *Several days of written stand-ups (what I did / what I will do / what is blocking me). Choose
messages from at least two different members, with dates visible.*

### Figure 3.7: Coordination of shared files and migrations

![Figure 3.7: Announcing a migration or a shared-file change](images/discord-coordination.png)

*Figure 3.7:* ✏️ *A real message announcing a database migration or a change to a shared file (for example the
VIS-01 migration `consultation/0001_initial`, or a line added to `config/urls.py`), and the reply.*

### Figure 3.8: Review requests and problem solving

![Figure 3.8: Review request or bug discussion](images/discord-review.png)

*Figure 3.8:* ✏️ *A review request for a pull request, or a bug found in cross-testing and how it was resolved.*

## 3.4 What the evidence shows

✏️ *Fahim: write 4–6 sentences, only claims the screenshots support. Suggested points:*
- *Every Must story had a card with its confirmation criteria, and its status matched GitHub.*
- *Ownership was clear: each card had one owner.*
- *The team coordinated shared files and migrations before changing them, which kept merge conflicts rare.*
- *Daily written updates made blockers visible (for example waiting for the queue entry table before QUE-03).*
- *An honest limitation, if true: for example that cards were sometimes updated after the work rather than during it.*

---
[← 2. SDS](02-Software-Design-Specification) · [Home](Home) · Next: [4. Architectural Pattern](04-Architectural-Pattern)
