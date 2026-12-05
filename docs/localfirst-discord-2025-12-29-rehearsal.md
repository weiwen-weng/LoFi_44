# LocalFirst Discord — speaker rehearsal

**When:** 29 Dec 2025  
**Audience:** LocalFirst Discord (casual meetup)  
**Deck:** Library → `07-localfirst-talk` → [[wiki:W-TALK01]] … [[wiki:W-TALK10]]  
**Total time:** ~15–20 minutes at normal pace (+ Q&A)

Speak at a comfortable pace. ~15 min is a tight read-through; ~18–20 min is natural with short pauses, one live glance at a ticket/file, and walking the Sync diagram.

---

## Setup (before you unmute)

1. Open this repo in **Gitoza**.
2. Library → folder **07-localfirst-talk** → **01 Hello — Weiwen Weng** (`W-TALK01`).
3. Optional: second pane with one real ticket open (files-on-disk moment for slides 03–04).
4. Stay on the `gitoza` branch; know where **Sync** is if someone asks.

**Goal:** curiosity + gitoza.com / try-the-app — not a hard close.

---

## Opener (~45 sec)

**Say this:**  
Hi everyone — thanks for having me. I’m Weiwen. Tonight I’m not using PowerPoint. These “slides” *are* Gitoza wiki pages in a real git repo — which is kind of the whole point of the talk. If you’ve never seen the product, you’re watching the product right now.

**Click / show:** Stay on `W-TALK01`.

**Don’t say:** Long product roadmap, pricing, “disrupt Jira.”

---

## Slide 01 — Hello (~1.5 min) · `W-TALK01`

**Say this:**  
I’m Weiwen Weng. Originally from China, living and working in Germany for more than twelve years as a test automation engineer. I’ve spent a lot of that time between code, CI, and the tools teams use to track quality work. Today I want to share why I built Gitoza — and why local-first matters for test and task management, not only for notes apps.

**Click / show:** Next → `W-TALK02`.

**Don’t say:** Full CV, employer names, long China/Germany story.

---

## Slide 02 — The pain (~2–2.5 min) · `W-TALK02`

**Say this:**  
As a test automation engineer I hit the same pain a lot of developers share. Test management tools are bloated — heavy UIs, lots of clicks, lots of status theater. Meanwhile everyone uses AI to write code, but as a tester it’s still painful to manage manual cases in Jira and Xray, then mark them as automated and keep that mapping honest.

MCP is an option, but the setup, authentication, and security overhead can eat a whole week — and for a small team that wants to stay agile, that’s often not worth it. Test and task management becomes the bottleneck: developers and product managers also burn time aligning ticket status so everything stays “actual.”

**Click / show:** Next → `W-TALK03`. Pause half a beat after “bottleneck.”

**Don’t say:** Bash specific vendors for minutes; skip MCP deep-dive.

---

## Slide 03 — What if… (~1.5–2 min) · `W-TALK03`

**Say this:**  
So I asked: why not manage tickets and test cases as Markdown files? Then we can use Cursor or Claude to create cases, link manual cases to automation, because tickets, tests, and code all live on the same disk — in the same repo. No copy-paste between a SaaS board and the IDE. That’s why I built Gitoza. And yes — you’re looking at it right now.

**Click / show:** Briefly open a ticket or show Library path on disk if useful; Next → `W-TALK04`.

**Don’t say:** Implementation history / “I spent N years…”

---

## Slide 04 — Meet Gitoza (~2 min) · `W-TALK04`

**Say this:**  
Gitoza is a local-first desktop app — Linux, Mac, and Windows. Think Obsidian-like Markdown rendering, but with dedicated rules: what is a ticket, what is a test, what is a run, and how they link. There’s a quick UI to review tickets and tests without fighting a web app.

For search and speed I use SQLite as a cache — but Markdown files are always the source of truth. If you open the repo in an editor, you see the same data. That matters for trust, for AI, and for git history.

**Click / show:** Point at the table on the slide; Next → `W-TALK05`.

**Don’t say:** Full architecture tour, every sidebar view.

---

## Slide 05 — Built for teams (~2 min) · `W-TALK05`

**Say this:**  
This is not a todo-list app or a personal task manager. It’s for teams — that’s why Git is involved. Git gives us versioning and a shared history. It is *not* used as magic sync in the Dropbox sense.

The hard part is human: branch merges and conflicts overwhelm non-technical people. A lot of teammates find Git intimidating. So I’m building an engine and UI that handles potential conflicts so everyone on the team can stay comfortable — without becoming a Git expert.

**Click / show:** Next → `W-TALK06` (main visual).

**Don’t say:** “We replace GitHub”; don’t promise zero conflicts forever.

---

## Slide 06 — Sync workflow (~2–2.5 min) · `W-TALK06`

**Say this:**  
Here’s the workflow. We stick to the `gitoza` branch. You hit Sync. Under the hood we rebase onto `origin/gitoza`. If there are conflicts, the conflict UI helps you resolve them. Then we commit local changes and push.

So: Git versions the work; Sync does rebase-then-push; the UI absorbs the scary part. You don’t need to teach every teammate interactive rebase on the command line.

**Click / show:** Walk the Mermaid top → bottom slowly; optionally point at Sync once; Next → `W-TALK07`.

**Don’t say:** Rebase vs merge holy war; don’t live-demo a broken conflict unless rehearsed.

---

## Slide 07 — Why Markdown wins (~1.5 min) · `W-TALK07`

**Say this:**  
Advantage one: it’s quick. Like Obsidian, parents, children, releases, and test runs can link in Markdown. Local means no waiting on a heavy SaaS UI. Links stay readable in git diffs too — which is great for review and for AI tools reading the repo.

**Click / show:** Next → `W-TALK08`.

**Don’t say:** Compare every PKM tool.

---

## Slide 08 — AI-native (~1.5–2 min) · `W-TALK08`

**Say this:**  
Advantage two: AI-friendly. Because everything sits next to the code, you can ask Cursor: is this ticket already implemented? Or: is this wiki page outdated? Agents and humans edit the same files. That closes the gap between “the board says done” and “the repo says done.”

**Click / show:** Next → `W-TALK09`.

**Don’t say:** Claim “fully autonomous QA”; don’t oversell agents.

---

## Slide 09 — Data safety / GDPR (~2–2.5 min) · `W-TALK09`

**Say this:**  
Advantage three: data safety. In Germany and Europe, GDPR and Datenschutz make companies skeptical about uploading test data to yet another SaaS cloud. Test cases, bugs, screenshots, customer scenarios — that’s sensitive.

As a solo developer I have almost no chance to convince Infosec to put valuable data in *my* cloud. Audit will never allow that lightly. But a desktop app where Markdown lives in the customer’s own git repo — that architecture is acceptable. Their data stays in their repo, under their controls.

**Click / show:** Next → `W-TALK10`.

**Don’t say:** Legal advice; don’t claim “GDPR certified.”

---

## Slide 10 — Audit + thanks (~2 min) · `W-TALK10`

**Say this:**  
Looking ahead: many companies need ISO-style evidence that test case changes and executions are documented and auditable. That’s natural in a git world. Gitoza leans on rebase so history stays linear in commit history — changes are hard to forge quietly.

Thanks for listening — if you want to try Gitoza, start at **gitoza.com**. Happy to take questions.

**Click / show:** Leave on `W-TALK10`; open chat for Q&A.

**Don’t say:** Long ISO certification claims you can’t back; don’t stack five CTAs.

---

## Close (~45 sec)

**Say this:**  
One line to leave you with: tickets, tests, and wiki as Markdown in *your* repo — local-first, AI-friendly, team-ready via Git. Questions?

**CTA (pick one):** gitoza.com  

---

## Timing cheat sheet (normal pace)

| Slide | Target |
|-------|--------|
| Opener | 0:45 |
| 01 Hello | 1:30 |
| 02 Pain | 2:15 |
| 03 What if | 1:45 |
| 04 Meet Gitoza | 2:00 |
| 05 Teams / Git | 2:00 |
| 06 Sync diagram | 2:15 |
| 07 Markdown | 1:30 |
| 08 AI | 1:45 |
| 09 GDPR | 2:15 |
| 10 Audit + thanks | 2:00 |
| Close | 0:45 |
| **Total** | **~17–20 min** |

If you run long: shorten 02 and 09 first. If you run short: linger on 06 (diagram) and the live ticket glance on 03–04.

---

## Q&A prompts (if room goes quiet)

- “Want me to open a ticket file on disk?”
- “Curious how Sync differs from plain git push?”
- “Anyone here fighting Jira/Xray + AI coding workflows?”
