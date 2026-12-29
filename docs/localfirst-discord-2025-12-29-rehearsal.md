# LocalFirst Discord — speaker rehearsal

**When:** 29 Dec 2025  
**Audience:** LocalFirst Discord (casual meetup)  
**Deck:** Library → `07-localfirst-talk` → [[wiki:W-TALK01]] … [[wiki:W-TALK11]]  
**Total time:** ~15–20 minutes at normal pace (+ Q&A)

Speak at a comfortable pace. ~15 min is a tight read-through; ~18–20 min is natural with short pauses, one live glance at a ticket/file, and walking the Sync diagram.

**Tone:** peer share — a problem + the app you built — not a hard sales pitch. Soft CTA only in the last ~20 seconds.

**Pronunciation tip:** Say **SaaS** as “sass”.

---

## Setup (before you unmute)

1. Open this repo in **Gitoza**.
2. Library → folder **07-localfirst-talk** → **01 Hello — Weiwen Weng** (`W-TALK01`).
3. Optional: second pane with one real ticket open (files-on-disk moment for slides 03–04).
4. Have the dummy repo with **2,006 cases** already connected, so you can switch to it on slide 04.
5. Stay on the `gitoza` branch; know where **Sync** is if someone asks.

**Goal:** useful ideas for the room; curiosity is enough. One soft pointer to gitoza.com at the end.

---

## Slide 01 — Hello (~1.5–2 min) · `W-TALK01`

**Say this:**  
Hi everyone — thanks for having me. I'm Weiwen Weng. I'm originally from China, and I've been living and working in Germany for over ten years. As a test automation engineer, I've spent most of that time living between code, CI, and the tools teams use to track quality. Today, I'd like to share **Gitoza** — an app I built — and why I think local-first really matters for test and task management.

**Click / show:** Stay on `W-TALK01`, then Next → `W-TALK02`.

**Don’t say:** Full CV, employer names, long China/Germany story; pricing; “disrupt Jira.”

---

## Slide 02 — The pain (~2–2.5 min) · `W-TALK02`

**Say this:**  
As a test automation engineer I hit the same pain a lot of developers share. Test management tools are bloated — heavy UIs, lots of clicks, your data is locked in a SaaS cloud, out of reach for your AI tools. Everyone's using AI to write code now, yet testers are still stuck in tools like jira and Xray — writing manual cases, flipping statuses to 'automated', and linking user stories to test IDs, just to keep the mapping honest.

MCP is an option, but the setup, authentication, and security overhead can eat a whole week — and for a small team that wants to stay agile, that’s often not worth it. I think, Test and task management becomes the bottleneck: developers and product managers also burn time keeping ticket status actual

**Click / show:** Next → `W-TALK03`. Pause half a beat after “bottleneck.”

**Don’t say:** Bash specific vendors for minutes; skip MCP deep-dive.

---

## Slide 03 — What if… (~1.5–2 min) · `W-TALK03`

**Say this:**  
So I asked: why not manage tickets and test cases as Markdown files? Then we can use Cursor or Claude to create cases, link manual cases to automation, because tickets, tests, and code all live on the same disk — in the same repo. No need anymore to copy-paste between a web board and the IDE.

Look at this picture. Closed software keeps the data behind a click and web UI and a vendor database. The AI agent can only reach it through an MCP bridge — an access hole. When the work is Markdown on disk, the same agent can read and write those files directly and efficiently. you can save a lot of token here compared with MCP.

That question became Gitoza — and yes, you’re looking at those files right now. This slide is Markdown, rendered in Gitoza as a wiki page. we can enter edit mode and switch to markdown, you can see the markdown body of this ticket.

**Click / show:** Walk the diagram left to right. Briefly open a ticket or show Library path on disk if useful; Next → `W-TALK04`.

**Don’t say:** Implementation history / “I spent N years…”

---

## Slide 04 — Meet Gitoza (~2.5–3 min) · `W-TALK04`

**Say this:**  
What I built is a local-first desktop app — Linux, Mac, and Windows. Think Obsidian-like Markdown rendering, but with dedicated rules: what is a ticket, what is a test, what is a run, and how they link.

For search and speed I use SQLite as a cache. Even with more than two thousand cases, I can still find a ticket quickly.

Let me show you. I’ll switch to another repo — a dummy test project with 2,006 cases. I’ll search for priority equals high. Four matching cases show up right away. I can click through them, and each case opens immediately.

Markdown files are still the source of truth. If you clone the repository on another machine, you get the same tickets and the same test cases.

**Click / show:** Point at the table on the slide. Switch to the dummy repo, search `priority = high`, then click through the four results. Next → `W-TALK05`.

**Don’t say:** Full architecture tour, every sidebar view, platform marketing.

---

## Slide 05 — Built for teams (~2 min) · `W-TALK05`

**Say this:**  
gitoza is not meant to be a personal todo list. It’s for teams — that’s why Git is involved. Here, Git is used as the sync solution.

The hard part is human: branch merges and conflicts overwhelm non-technical people. A lot of teammates find Git intimidating. So I built a UI that makes this easier. Users just hit Sync, review their changes, and if a conflict appears, they choose keep mine or keep shared. No need to resolve conflicts in an editor.

**Click / show:** Next → `W-TALK06` (main visual).

**Don’t say:** “We replace GitHub”; don’t promise zero conflicts forever.

---

## Slide 06 — Sync workflow (~2–2.5 min) · `W-TALK06`

**Say this:**  
Here’s the workflow that is already implemented. We stick to the `gitoza` branch. You hit Sync. Under the hood we rebase onto `origin/gitoza`. If there are conflicts, the conflict UI helps you resolve them with keep mine or keep shared. Then we commit local changes and push.

**Click / show:** Walk the Mermaid top → bottom slowly; optionally point at Sync once; Next → `W-TALK07`.

**Don’t say:** Rebase vs merge holy war; don’t live-demo a broken conflict unless rehearsed.

---

## Slide 07 — Why Markdown wins (~1.5 min) · `W-TALK07`

**Say this:**  
First, **speed**. Just like Obsidian, your tickets, tests, and links are plain Markdown — everything is local, so there's zero waiting on a cloud database. Second, **control**: before anything gets pushed to remote, humans can review every AI change right inside a standard Git diff, This is true human-in-the-loop.

**Click / show:** Next → `W-TALK08`.

**Don’t say:** “Advantage one of Gitoza”; don’t compare every PKM tool.

---

## Slide 08 — AI-native (~1.5–2 min) · `W-TALK08`

**Say this:**  
because everything sits next to the code, I can ask Cursor: is this ticket already implemented? Or: Update the wiki to match the latest code. Agents and humans are editing the exact same files — which finally closes the gap between 'the board says done' and 'the repo says done.'"

**Click / show:** Next → `W-TALK09`.

**Don’t say:** “Advantage two”; claim “fully autonomous QA”; don’t oversell agents.

---

## Slide 09 — Data safety / GDPR (~2–2.5 min) · `W-TALK09`

**Say this:**  
Why does this fit so many EU teams? Because in Germany and across Europe, GDPR and data protection make companies really cautious about sending sensitive test data to another SaaS cloud. Test cases, bug screenshots, customer scenarios — all of that is sensitive. And it comes down to **data sovereignty**: who actually owns and controls the data.

As a solo developer, I have almost zero chance to convince Infosec to trust me with that data in my cloud — an audit would shut that down immediately. But a desktop app where everything stays as Markdown inside *their own* Git repo? That's something teams can actually get approved. Their data stays where it belongs — in their repo, under their control."

**Click / show:** Next → `W-TALK10`.

**Don’t say:** “Advantage three”; legal advice; don’t claim “GDPR certified.”

---

## Slide 10 — Audit (~1.5–2 min) · `W-TALK10`

**Say this:**  
Looking ahead, many companies need ISO-style evidence that test changes and executions are documented and auditable. In a Git world, that comes naturally — with linear commit history and protected branches, changes are very hard to alter quietly.

Built on this architecture, a lightweight ALM — Application Lifecycle Management — isn't just an idea. It's genuinely feasible.That's actually my next step, and I'm actively working on it.

**Click / show:** Next → `W-TALK11`.

**Don’t say:** Long ISO certification claims; don’t add the website here; don’t say conflict UX is unfinished.

---

## Slide 11 — Thanks (~45–60 sec) · `W-TALK11`

**Say this:**  
Thanks for listening. For more details later, check out **[gitoza.com](http://gitoza.com)** — but mostly, I'm here for the discussion. Any questions?

**Click / show:** Leave on `W-TALK11`; open chat for Q&A.

**Don’t say:** Stack CTAs or “please try my app” twice.

---

## Timing cheat sheet (normal pace)

| Slide | Target |
|-------|--------|
| 01 Hello | 1:45 |
| 02 Pain | 2:15 |
| 03 What if | 1:45 |
| 04 Meet Gitoza | 2:45 |
| 05 Teams / Git | 2:00 |
| 06 Sync diagram | 2:15 |
| 07 Markdown | 1:30 |
| 08 AI | 1:45 |
| 09 GDPR | 2:15 |
| 10 Audit | 1:45 |
| 11 Thanks | 0:45 |
| **Total** | **~17–20 min** |

If you run long: shorten 02 and 09 first. If you run short: linger on 04 (search demo), 06 (diagram), and the live ticket glance on 03.

---

## Q&A prompts (if room goes quiet)

- “Want me to open a ticket file on disk?”
- “Curious how Sync differs from plain git push?”
- “Anyone here fighting Jira/Xray + AI coding workflows?”
- “What would make Git-backed tickets feel safe for non-devs on your team?”
