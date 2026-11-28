# 3. Trello and Discord Evidence

**Owner:** Fahim (C)  
**Status:** Done

This section shows how the team shared plans, tracked tasks and communicated. All screenshots come from the
team's real Discord server and Trello board; nothing is staged or recreated.

## 3.1 Tools and how we used them

| Tool | What it was used for | Link |
|---|---|---|
| Discord | The team's coordination server "Software": shared the technology decisions, team structure and coding standards; posted the Trello and GitHub links; announced merges and next steps | Private server |
| GitHub | Code, branches, pull requests, CI checks and this Wiki | https://github.com/Arafat77-alt/ClinicQ |
| Trello | Story board: one card per user story, with owner, priority label and pull request number | [Team Trello board](https://trello.com/b/v5lQAdsz) |

The Discord server was created on 7 November 2026 with separate channels for information (*welcome-and-rules*,
*notes-resources*), work (*general*, *coding-team*, *srs*, *project-documentation*, *diagrams*, *dev*) and voice
meetings (*Lounge*, *Study Room 1*, *Study Room 2*).

## 3.2 Trello: task tracking and ownership

**How the board was used.** The Trello board was created on 7 November 2026, and its link was shared in Discord the
same day (Figure 3.4). At first it was used at deadline level (Figure 3.3). During development, day-to-day
coordination happened mainly in Discord and on GitHub (pull requests named by story code), and story cards were not
kept on the board. On 25 November 2026, at the start of the final-report week, the board was brought up to date so
that it shows the true status of every story. The card dates in Trello reflect this.

### Figure 3.1: The board after it was brought up to date

![Figure 3.1: Team Trello board](images/trello-board-full.png)

*Figure 3.1: The team board on 25–26 November 2026. **Done – Release 1** holds the 26 Must stories, each with its pull
request number and owner, matching the merged pull requests in
[Section 1.3](01-Software-Requirements-Specification#13-traceability-must-stories-to-pull-requests-and-tests).
**Backlog – Release 2/3** holds the 36 Should and Could stories that had not been built at that point (QUE-11, the
waiting-room display, was built afterwards in PR #36). **Final report – Wiki sections** tracks the report sections by
owner, and **Review / Testing** holds the sections waiting for a teammate's review. Each card has a member label
(colour) and avatar, and Must cards have a red label.*

### Figure 3.2: Task ownership

![Figure 3.2: Board filtered by one member](images/trello-ownership.png)

*Figure 3.2: The board filtered to one member (Fahim). It shows his stories in Done (SYS-04, QUE-03, QUE-09, QUE-10,
VIS-01, with the SYS-04 confirmation checklist at 5/5), his report sections in Review / Testing, and the shared
Acceptance Test Log card. Ownership on the board follows the pull request authors on GitHub: Arafat (accounts,
schedules, search and booking), Munim (check-in, doctor queue, call next, notifications), Fahim (walk-in,
emergencies, queue fixes, printed schedule, visit notes) and Ishmam (doctor profiles, phone layout, completion,
live estimate).*

### Figure 3.3: Earlier use of Trello

![Figure 3.3: "This Week" card created on 7 November 2026](images/trello-activity.png)

*Figure 3.3: The earliest card on the board, created by Shibly Arafat Chowdhury on 7 November 2026 for the project's
second deadline (10 November), with a checklist for coding, documentation and submission. It shows the board was set up
early, at deadline level, before story-level tracking started on 25 November.*

## 3.3 Discord: team communication

### Figure 3.4: Project set-up shared with the team

![Figure 3.4: #general channel on 7 November 2026](images/discord-general-setup.png)

*Figure 3.4: The #general channel of the "Software" server. On 7 November 2026, Arafat shared the technology decisions
(ClinicQ_Technology_Decisions.pdf), the Trello board link and the GitHub repository link, so every member worked from
the same sources. The left side shows the server's channel structure.*

### Figure 3.5: Team guidelines and role briefings

![Figure 3.5: Guidelines shared in #general](images/discord-guidelines.png)

*Figure 3.5: #general on 7–8 November 2026. Arafat shared the team structure and workflow guideline, the build-team
briefing for members A and B, and the documentation and quality team guide. He also posted the set-up instructions after
the project skeleton was merged ("Run git pull, then Copy-Item .env.example .env, then docker compose up --build").*

### Figure 3.6: Coding-team channel: standards and progress updates

![Figure 3.6: #coding-team channel](images/discord-coding-team.png)

*Figure 3.6: The #coding-team channel. On 7 November the coding standard and code review guides from the course were
shared. On 8 November Arafat announced the merged skeleton. Later posts are progress updates and coordination
between members: on 22 November Fahim announced his merged stories and told teammates what they needed (the missing
doctor-profile templates for Ishmam; the emergency-alert function for Munim's doctor queue page); on 25 November he
announced the Wiki structure and the updated Trello board.*

## 3.4 What the evidence shows

- **Discord was the team's coordination channel.** Shared decisions, guidelines and links were posted there from the
  first day (Figures 3.4 and 3.5). Progress and hand-offs between members were announced there (Figure 3.6).
- **Ownership was clear.** Each story had one owner, and the owners on the board match the pull request authors on
  GitHub (Figure 3.2, Section 1.3).
- **The board matches the code.** Every Done card corresponds to a merged pull request, and the backlog shows honestly
  what was not built (Figure 3.1).
- **Lessons learned.** The Trello board was not updated during the sprints, so it could not show progress over time,
  and written updates in Discord were occasional rather than daily. In a future project the team would move cards as
  part of opening and merging each pull request, and post a short daily update, so that progress is visible at all
  times.

---
[← 2. SDS](02-Software-Design-Specification) · [Home](Home) · Next: [4. Architectural Pattern](04-Architectural-Pattern)
