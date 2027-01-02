# compagnon

[Français](README.fr.md) · **English**

**A method for an agent to learn from you, and to earn its autonomy through evidence.**

Not software. Not a dependency. A folder of text files, and a doctrine that brings them to life.

> **Language.** The method's files (doctrine, template, procedures) are written in French for now.
> Your agent reads them without trouble and works with you in your own language: you never have to
> read them yourself to use it.

## What it looks like

The agent keeps its memory in text files. If you would rather take it in at a glance, an optional
**screen** displays it, with nothing to install: you double-click a page. At the top, what is
waiting for your decision; below, the mistakes that hold back its level-ups and the rules it is
learning.

![The screen of an instance: what awaits your decision, the brake, the mistakes and the rules to confirm](images/ecran-instance.png)

With several agents, the **coordination view** puts the whole team on one page: each agent's
pending decisions, with the agent's recommendation, then the deadlines.

![The coordination view: the whole team's pending decisions and the deadlines](images/vue-coordination.png)

_Screenshots taken on the fictitious examples shipped in [`ecran/`](ecran/): no real data._

To follow several agents from your computer, the optional
[**Compagnon AIOS**](https://github.com/webdigit/compagnon-AIOS) app shows them on a **Floor**
(the *Plateau*): working at their desk, resting in the lounge, in the waiting room when they need
your decision, in the infirmary when the Doctor has found a problem. You accept a recommendation
there in one click.

![The Compagnon AIOS Floor: agents at their desk, in the lounge, or waiting for your decision](images/aios-plateau.png)

_Fictitious agents. The app's interface is in French._

---

## Install

Two methods. The first needs neither git nor any file handling: your agent does the installing.
For that it needs the right to write to a folder on your computer: **Cowork** mode in the Claude
desktop app, Claude Code, or the **Codex** desktop app. A conversation on claude.ai, in the
browser, cannot do it: use method 2 instead.

### Method 1: let the AI install it (recommended)

1. **Create an empty folder** on your computer, for example `Documents/my-agent`.
2. **Open that folder as a project.** In the Claude desktop app, in Cowork mode: create a project
   and choose that folder. In Codex: open that folder as a project.
3. **Open a conversation** in that project and paste this instruction:

   ```
   Install compagnon in this folder.
   Follow the procedure in this file step by step, without skipping any step:
   https://raw.githubusercontent.com/webdigit/compagnon/main/INSTALLATION-ASSISTEE.md
   If you cannot read that address, tell me: I will download the repository into this folder.
   Talk to me in English.
   ```

4. **Answer its questions**, one at a time: who you are, what the agent should learn first, what it
   must never do. It writes the `ai-memory/` folder from your answers, and places at the root the
   file each tool reads on startup (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`). It fetches the template
   separately: your folder never becomes a copy of this repository.
5. **Do the step it cannot do for you.** In Claude, it asks you to paste a text into the **Project
   instructions**. That is what makes the agent reread its memory in every new conversation, and
   what gives its scheduled tasks that memory too. Without this step, the folder exists but nobody
   reads it. In Codex, there is nothing to paste: `AGENTS.md` is enough, you just check that it is
   at the root.
6. **End the installation conversation there.** It set the agent up, it is not the agent: whatever
   you want the agent to do next, ask for it in the agent's own conversations.
7. **Check**, in a **new** conversation in the same project: "Who are you, what is your session
   ritual, and what must you produce at the end?". The agent should answer under the name you chose
   and describe its ritual. If it stays vague, step 5 did not take.

### Method 2: by hand

1. **Download the repository**: green **Code** button at the top of this page, then **Download
   ZIP**, and unzip it.
2. **Copy `template/`** into your project folder, under the name `ai-memory/`, and fill in what is
   marked to be filled in.
3. **Copy the three files from `entrees/`** (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`) to the root of
   the project, with the agent's name filled in. On a Claude project, **also paste the filled-in
   NOYAU** (the core), then `noyau-local.md` right after it, into the Project instructions; or, on
   trial, the pointer `entrees/INSTRUCTIONS-PROJET.md`, which will never need pasting again. Under
   Codex, `AGENTS.md` is enough.
4. **Check** with the same question, in a fresh conversation.

The detail of each step, the other tools and the known pitfalls are in
[`INSTALLATION.md`](INSTALLATION.md). Allow twenty minutes to install, and a week of real use before
the system starts to be worth something.

---

## Using it well

- **Close every conversation.** Before leaving it, say "close" (*clôture*). The agent produces its
  `MISE À JOUR MÉMOIRE` (memory update) block: what it learned, what it wrote, what awaits your
  decision. A conversation closed without that block has learned nothing. Reread it: that is where
  complacency shows.
- **A simple question does not cost a work session.** If you only want to talk about its memory,
  how it works or the project, with no case to handle and no action to take, the agent reads the
  bare minimum and closes in one line. As soon as something needs doing, or when in doubt, it goes
  back to its full ritual.
- **Close before the conversation overflows.** When a conversation grows long, the tool summarises
  older exchanges to make room, and whatever was not written down is lost. Close, then open a fresh
  conversation in the same project.
- **To pick up again, open a new conversation, not the old one.** No need to paste the history: the
  agent rereads its memory on opening and starts from what is written, not from what was said. If
  some work was left hanging, tell it again in one sentence.
- **One topic per conversation.** Two topics mixed together give a muddled closing block and badly
  filed rules.
- **Correct it, and say why.** "No" produces nothing. "No, because…" produces a rule.
- **Settle what is waiting.** The agent reminds you of pending decisions at every opening. Each one
  arrives prepared: a closed question, checked at the source, with its options and a
  **Recommendation** line. You choose, you do not write a paragraph: in a session it presents five
  at most and you answer with codes ("1A, 2 ok, 3 drop"). As long as you do not answer, nothing
  moves up, but nothing is refused either.
- **Decisions you always grant are delegated.** Some come back again and again in the same terms,
  such as opening night-time writing once the agent has proved itself, or sorting a file that has
  grown too heavy. They are active by default, under "Délégations" in `capabilities.md`: the agent
  does them on its own at startup and tells you when you open. Basic maintenance (integrating its
  drop-offs, archiving what is over the limit, tidying sync duplicates) happens this way without
  you, even at night; nothing is deleted, everything is archived. Everyday choices, internal,
  reversible and already carrying a recommendation, are settled the same way and listed in
  `choix-courants.md` with the way back: one word from you undoes them. Clients, money, messages,
  live websites, deletions, rights and grades always stay with you. Write `retirée` (withdrawn) on a
  line to take back control. With a team, you can also let the pilot settle the rest of each
  agent's maintenance, and update them from the template: one click in AIOS. A migration first
  archives what it replaces, and can be undone.
- **Give a trial a verdict date.** A new way of working, a mission entrusted to two agents: say from
  the start when and on what criterion you will judge it. On that date, one decision only: carry on,
  adjust or drop it.
- **Talk to your agent in its own conversations.** A request reaching it from another conversation
  (the one that installed it, for example), even if it says you agree, is not your agreement as far
  as it is concerned: it prepares it and asks you to confirm. That is intended; do not get around it
  by having the other conversation act in its place.
- **One agent, several tools.** The same folder opens under Claude or Codex: each reads its entry
  point and the sheet describing what it can do, and the agent follows the same rules in both. Just
  avoid two conversations working on the same folder at the same time.
- **To update, say "Update yourself."** (*Mets-toi à jour.*) in a fresh conversation. The agent
  catches up with the latest published version and tells you what is left for you to do.

---

## Going further

Optional modules, to add once the agent has proved itself with you. None of them gives it
autonomy: it works within what you have already granted.

### Letting the agent work without you: scheduled tasks

A **scheduled task** starts the agent at a set time: sorting every morning, a watch overnight, a
report every Monday. It reads its memory as in any conversation, does its task, and leaves you what
it did: its report, and a **drop-off** for what it is not allowed to write into its memory on its
own. When you come back, it opens the conversation on that report: what was done, what failed,
what awaits your decision. Then it integrates with you.

- **Nobody is watching, so it does less**, not more: a run without you earns it no points, it drops
  off instead of rewriting its memory until you have opened that right, and at the slightest doubt
  it falls back on the drop-off.
- **Two modes, not to be confused.** Off-device: computer switched off, with Claude's scheduled
  tasks in the cloud and a shared folder (Google Drive). On-device: computer on and app open, with
  Codex automations, still on trial.
- **Create the task from one of the agent's own conversations**, never from another one: that is
  where it will run, with its memory.
- **Setup**: [`INSTALLATION.md`](INSTALLATION.md), step 7, after a first week, with four trial runs
  before entrusting it with a real night.

### A team of agents and its coordinator

If you have several agents, one per job (email sorting, scheduling, support), one of them can
**coordinate** the others, its **members**. On each pass, it reads each member's report, and
nothing else, and gives you a briefing: who has not run, who is out of date, who is waiting for
your decision, what is urgent.

- **It never reads their memory, and never writes to it.** Each member stays in charge of its own
  house, and publishes only its report.
- **Restarting a member is earned.** A member has not run: at first, the coordinator offers to
  restart it. Then, member by member and grade after grade, you can open the right to restart it on
  its own and run a test task, then to pause and resume its task, then to edit its text. Never to
  delete it, and never to touch its own instructions.
- **A restart is the only instruction from another agent that a member accepts**, and only from
  its coordinator. It can make it redo its task, or focus on it; it can neither extend it nor open
  anything for it.
- **Your decisions go through it, if you wish.** Rather than hopping from conversation to
  conversation, you open a **decision channel**: each member's questions go up to the coordinator,
  you decide once in its conversation, and it copies your decision word for word to the member, who
  applies it. It passes things on, it does not decide.
- **Giving it the right to instruct can be delegated**, member by member and on both sides: its
  instruction then counts as yours on the member's work (what to do, when), never on what the
  member is allowed to do. The questions it raises go up to the coordinator, and to it alone. You
  withdraw it with a word.
- **It can look after its members.** With one click in AIOS, you can let the coordinator, acting as
  pilot, settle the routine maintenance of a member and migrate it to a new template version.
  Never grades, never deletion, never its own maintenance; the first correction from you closes it
  again.
- **A view of the whole team.** The coordination view puts on one page each agent's pending
  decisions, the deadlines, the autonomy requests, and one line per agent. An "ok" box prepares the
  sentence to paste into the coordinator's conversation: it decides nothing for you. An agent can
  also join the team **read-only**, to be seen without being restarted.
- **One level only**: a coordinator does not coordinate other coordinators.
- **It has run**: on 04/10/2026, a coordinator restarted a late member on its own, with the computer
  off, and the member delivered its report stating who had restarted it.
- **Setup**: ask the chosen agent to "add the compagnon team module"
  ([`INSTALLATION-ASSISTEE.md`](INSTALLATION-ASSISTEE.md), "À part : poser le module équipe"). Each
  member must then learn who coordinates it: the agent gives you a sentence to paste into a
  conversation of each member.

### Two agents on the same work: the pair

Two agents can work together, one **piloting**, the other **executing**: a coding agent and its
reviewer, an agent that prepares and another that sends. You need two separate projects, each with
its own memory, and each must be able to read the other's folder (same shared storage, for
example).

- **Each writes at home and reads at the other's.** Each agent publishes in its own **exchange
  folder**, one subfolder per colleague, and reads at the other's only what is addressed to it.
  Never its memory, never the rest of its project.
- **A mission states the evidence it expects.** The pilot asks for it, the executor delivers it,
  the pilot reviews it. That review is a peer's opinion, not yours: it grants nothing.
- **A brake**: three refusals in a row stop the mission and bring it to you. A closed mission is
  filed away, nothing is erased. If the pilot finds a fundamental mistake at the executor's, it
  opens a correction mission: the executor corrects it at home.
- **The pace is adjustable**: a light scheduled task can pick up the exchanges between two passes,
  without rereading the whole memory.
- **Setup**: in a conversation of each of the two agents, ask to "set up a compagnon pair"
  ([`INSTALLATION-ASSISTEE.md`](INSTALLATION-ASSISTEE.md), "À part : poser une paire").

### Supervising all your agents: Compagnon AIOS

[Compagnon AIOS](https://github.com/webdigit/compagnon-AIOS) is a free app that reads your agents'
folders on your computer and shows you, in one place, what is waiting for your decision. It does
no AI reasoning itself and does not write into your agents' memory: when you accept a
recommendation, it records a dated receipt and passes your agreement on in the agent's terminal.

- **The Floor**: an office seen from above, where each agent has its place according to what it is
  doing. A click opens its panel: the pending decision, the recommendation, the button to accept it.
- **The Doctor**: a health check of each instance (missing or oversized file, drop-offs awaiting
  integration, sync duplicate, decision without a recommendation), with what to do and a button to
  ask the agent for its recommendation.
- **The pilot**: in one click, you let the team's coordinator settle its members' maintenance and
  update them from the template, or you open the decision channel. AIOS also starts the pilot's
  round once a day, when it opens.
- **Install**: from the Claude desktop app (Windows or macOS), each person publishes their own copy
  and installs it as an app. AIOS can also install Claude CLI if it is missing. Instructions in the
  [compagnon-AIOS](https://github.com/webdigit/compagnon-AIOS) repository.

AIOS is optional: an instance works exactly the same without it.

### Handing off part of the work: sub-agents

On a tool that offers them, the agent can decide by itself to hand part of its task to a
**sub-agent**, often on a cheaper model: sorting hundreds of messages, searching public sources,
preparing a first draft or a comparison, proofreading a text with fresh eyes.

- **Only when it helps**: the part is well defined, can be done without the agent's memory, and
  costs more to do than to check. Otherwise the agent does it itself.
- **Never a write, never a message sent, never a decision, never its memory.** The sub-agent returns
  text. The agent checks it, reworks it and answers for it as its own work.
- **Nothing to install**: each tool's sheet says whether it offers them and which ones. This is not
  an autonomy: no grade, no line in the register. You close it with a word if you do not want it, or
  limit it to reading.

---

## The problem

Your agent is competent and amnesiac. You correct it, it understands, and next session it does the
same thing again. The work you put into correcting it accumulates nowhere.

Existing memories retain **facts**: your first name, your tech stack, your preferences. What you
need are **judgements**: what to check before asserting, which deadline is realistic, what must
never be promised to a client.

And a second thing is missing: nothing limits what the agent is allowed to do. It has your access,
so it can write, send, delete. The only thing stopping it is your vigilance, every single time.

## What compagnon does

It gives the agent a **decision brain** reread at every session, and an **autonomy ladder** that
only goes up on a dated decision from you.

In practice, after a few weeks of real use:

- a playbook of learned rules, each with its origin, its score and its maturity;
- a mistake log that names root causes, files each mistake in a family (design, verification,
  misalignment) to show what keeps coming back, and that **blocks** level-ups as long as a mistake
  stays open;
- concrete cases, reusable by analogy;
- a dashboard of the current state, where each point to settle carries the agent's recommendation;
- a catalogue of capabilities where each opening carries your name and its date;
- **periodic evaluations**, skill by skill, from intern to expert: the agent brings them back when
  due and prepares its file, you grant the grade. The review happens even if you forget about it;
- **operating procedures** for the technical chains nobody else documents, with their level of
  autonomy and their expiry date;
- and, if you have a use for it, an **exit report**: the only file readable from outside, by you in
  thirty seconds or by an agent that coordinates several of your instances;
- optional **work without you**: at a set time, the agent does its task, drops off what it is not
  allowed to write on its own, and reports back when you return (see "Going further");
- if you have several agents, an optional **team module**: one of them reads the others' reports,
  tells you who has not run or awaits your decision, and offers to restart them. It never reads
  their memory, and restarting on its own is an autonomy it earns, agent by agent. You can also
  route all your decisions through it, and see everything on one page (see "Going further");
- an optional **pair**, for two agents working together: each writes at home, the other comes to
  read (see "Going further").

**It belongs to no tool.** The memory is the same under Claude or Codex: one entry point per tool,
a sheet stating what each can and cannot do, and identical behaviour everywhere. What gets
proposed, executed or validated does not depend on the tool. Gemini has its slot, not yet tried.

And if text files bore you, an optional **reading screen**: a page you open with a double-click,
with nothing to install, which shows at the top what is waiting for your decision, with the
agent's recommendation. With a coordinator, a second page, the **coordination view**, shows the
whole team. Neither replaces nor writes anything. An instance without them works exactly the same.
For several agents on one computer, the [Compagnon AIOS](https://github.com/webdigit/compagnon-AIOS)
app goes further (see "Going further").

## What it is not

It is not a mechanical guarantee. The agent writes its own rules and scores itself. The method does
not make complacency impossible, it makes it **visible** to whoever rereads. It assumes that you
reread.

Read [`DOCTRINE.md`](DOCTRINE.md) before entrusting real work to your agent, especially its section
"Ce que compagnon ne prétend pas" (what compagnon does not claim). That is the document that
decides whether the method suits you.

## Who it is for

A solo operator or a small team working every day with an agent on a real job, and tired of
explaining the same thing again. You have to accept two things: rereading what the agent writes,
and granting autonomy yourself, one notch at a time.

## What is in the repository

| Path | Contents |
|---|---|
| `DOCTRINE.md` | **The method.** The principles, what it does not claim, and why it is text |
| `INSTALLATION.md` | How to install by hand, and the step that makes installations fail |
| `INSTALLATION-ASSISTEE.md` | The procedure the agent follows when asked to install (method 1). Written for it, not for you |
| `MIGRATIONS.md` | How a running instance catches up with a new version, with or without a local repository |
| `CHANGELOG.md` | Version history, **the only source of the version number** |
| `LICENSE` | CC BY 4.0, and exactly what the licence covers |
| `PUBLICATION.md` | The writing rules of the template, for whoever evolves it |
| `FORMAT.md` | The part of the format the reading screen interprets, so what you must not break unknowingly |
| `template/` | The canonical template: the sterile files, to instantiate, including `template/hotes/`, a short sheet per tool the agent runs on (Claude, Codex, Gemini), and `template/noyau/`, the modules the agent only reads when it needs them (off-device work, coordination, pair, sub-agents…) |
| `entrees/` | The entry points `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, to place at the project root: the file each tool loads on startup |
| `hotes/` | The service guides: where the agent works and what starts it when you are not there, service by service (Google Drive, Claude scheduled tasks, Codex automations on trial). Copied into `procedures.md` when work without an operator is set up |
| `ecran/` | The **optional** views, opened with a double-click: an instance's screen (`compagnon.html`) and a team's coordination view (`coordination.html`) |

> `template/` is written **from the doctrine**, never copied from an instance in production: no
> client data can end up in it. Only the "Du gabarit" part of the `template/hotes/` sheets reports
> what instances have observed about a tool, with no names or data, and with the date. The areas to
> fill in are marked, and each file carries a **fictitious** example flagged as such, to be removed
> at the first real case.

## Status

Before 1.0.0. The doctrine is drawn from instances in real production at WEBDIGIT srl, under
Claude, and on trial under Codex since October 2026. Doctrine questions remain open, listed at the
end of `DOCTRINE.md`: they will be settled before 1.0.0.

**The current version number is read in [`CHANGELOG.md`](CHANGELOG.md) and in the git tags, and
nowhere else.** No other file duplicates it, including this one: that is compagnon P7 applied to
the repository itself, after seeing it diverge in a single day.

## Licence

**Creative Commons Attribution 4.0 International (CC BY 4.0).** See [`LICENSE`](LICENSE).

You may read, copy, adapt and redistribute this method, **including commercially**, provided you
credit WEBDIGIT srl and provide a link to the licence.

**What you write in your instance belongs to you.** The rules your agent learns, your logged
mistakes, your cases and your autonomy decisions are not covered by this licence. Instantiating the
template does not oblige you to publish anything, and places no obligation on your daily work.
Attribution only concerns redistributing or adapting **the method itself**.
