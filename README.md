**English** · [Français](README.fr.md)

# compagnon

**A method for an agent to learn from you, and earn its autonomy through evidence.**

Not software. Not a dependency. A folder of text files, and a doctrine that keeps them alive.

> The method's files (doctrine, template, installation procedure) are written in French for now.
> This page is the English entry point; the French version is [`README.fr.md`](README.fr.md).

## What it looks like

The agent keeps its memory in text files. If you would rather take it in at a glance, an optional
**screen** displays it, with nothing to install: double-click a page. At the top, what is waiting
for your decision; below, the mistakes that hold back its promotions and the rules it is learning.

![The screen of one instance: what is waiting for your decision, the brake, the mistakes and the rules to confirm](images/ecran-instance.png)

With several agents, the **coordination view** puts the whole team on one page: the decisions each
one is waiting for, with the agent's recommendation, then the deadlines.

![The coordination view: the decisions the whole team is waiting for, and the deadlines](images/vue-coordination.png)

_Screenshots taken on the fictional examples shipped in [`ecran/`](ecran/): no real data._

---

## Install

Two methods. The first needs neither git nor any file handling: your agent does the installing. For
that it needs the right to write to a folder on your computer: **Cowork** mode in the Claude desktop
app, Claude Code, or the **Codex** desktop app. A conversation on claude.ai, in the browser, cannot
do it: use method 2 instead.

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
   ```

4. **Answer its questions**, one at a time: who you are, what the agent should learn first, what it
   must never do. It writes the `ai-memory/` folder from your answers, and puts at the root the file
   each tool reads at startup (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`). It fetches the template
   separately: your folder never becomes a copy of the repository.
5. **Do the step it cannot do for you.** In Claude, it asks you to paste a text into the **Project
   instructions**. That is what makes the agent reread its memory in every new conversation, and
   what gives its scheduled tasks that memory too. Without this step, the folder exists but nobody
   reads it. In Codex there is nothing to paste: `AGENTS.md` is enough, you only check that it is at
   the root.
6. **End the installation conversation there.** It set the agent up, it is not the agent: whatever
   you want it to do next, ask in the agent's own conversations.
7. **Check**, in a **new** conversation in the same project: "Who are you, what is your session
   ritual, and what must you produce at the end?". The agent should answer under the chosen name and
   describe its ritual. If it stays vague, step 5 did not take.

### Method 2: by hand

1. **Download the repository**: green **Code** button at the top of this page, then **Download
   ZIP**, and unzip it.
2. **Copy `template/`** into your project folder, under the name `ai-memory/`, and fill in what is
   marked to fill in.
3. **Copy the three files from `entrees/`** (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`) to the root of
   the project, with the agent's name filled in. On a Claude project, **also paste the filled-in
   NOYAU** (the core instructions), followed by `noyau-local.md`, into the Project instructions; or,
   on trial, the pointer `entrees/INSTRUCTIONS-PROJET.md`, which never needs pasting again. Under
   Codex, `AGENTS.md` is enough.
4. **Check** with the same question, in a fresh conversation.

The detail of each step, the other tools and the known pitfalls are in
[`INSTALLATION.md`](INSTALLATION.md). Allow twenty minutes to install, and a week of real use before
the system starts to be worth something.

---

## Using it well

- **Close every conversation.** Before leaving it, say "clôture" (close). The agent produces its
  `MISE À JOUR MÉMOIRE` (memory update) block: what it learned, what it wrote, what is waiting for
  your decision. A conversation closed without this block learned nothing. Reread it: that is where
  complacency shows.
- **A simple question does not cost a work session.** If you only want to talk about its memory, how
  it works or the project, with no case to handle and no action to take, the agent reads the bare
  minimum and closes in one line. As soon as something must be done, or when in doubt, it goes back
  to its full ritual.
- **Close before the conversation overflows.** When a conversation grows long, the tool summarizes
  the older exchanges to make room, and whatever was not written down is lost. Close, then open a
  fresh conversation in the same project.
- **To pick up again, open a new conversation, not the old one.** No need to paste the history back:
  the agent rereads its memory at the start and works from what is written, not from what was said.
  If a piece of work was left hanging, tell it again in one sentence.
- **One topic per conversation.** Two topics mixed together give a confused closing block and badly
  filed rules.
- **Correct it and say why.** "No" produces nothing. "No, because…" produces a rule.
- **Decide what is waiting.** The agent reminds you of pending decisions at every opening. Each one
  arrives prepared: a closed question, checked at the source, with its options and a
  **Recommendation** line. You choose, you do not write a paragraph: in a session it presents five at
  most and you answer with codes ("1A, 2 ok, 3 drop"). As long as you do not answer, nothing goes up,
  but nothing is refused either.
- **Decisions you always grant are delegated.** Some come back again and again in the same terms,
  such as opening night-time writing once the agent has proved itself, or sorting a file that has
  grown too heavy. They are active by default, under "Délégations" (delegations) in
  `capabilities.md`: the agent does them on its own at startup and tells you at the opening. Basic
  maintenance (integrating its drop-offs, archiving what overflows, tidying sync duplicates) happens
  this way without you, even at night; nothing is deleted, everything is archived. Write `retirée`
  (withdrawn) on a line to take back control. With a team, you can also let the pilot decide what
  remains of each agent's maintenance, and update it to the latest template: one click in AIOS. A
  migration first archives what it replaces, and can be undone.
- **Give a trial a verdict date.** A new way of working, a mission given to two agents: say from the
  start when and on what criterion you will judge it. On that date, a single decision: continue,
  adjust or drop.
- **Talk to your agent in its own conversations.** A request that reaches it from another
  conversation (the one that installed it, for example), even if it says you agree, is not your
  agreement as far as it is concerned: it prepares it and asks you to confirm. That is intended; do
  not get around it by having the other conversation act in its place.
- **One agent, several tools.** The same folder opens under Claude or under Codex: each one reads its
  entry point and the sheet describing what it can do, and the agent follows the same rules in both.
  Only avoid two conversations working on the same folder at the same time.
- **To update, say "Mets-toi à jour."** ("Update yourself.") in a fresh conversation. The agent
  catches up with the latest published version and tells you what is left to do on your side.

---

## Going further

Optional modules, to add once the agent has proved itself with you. None of them gives it
autonomy: it works within what you have already granted.

### Letting the agent work without you: scheduled tasks

A **scheduled task** starts the agent at a fixed time: a sort every morning, a watch at night, a
report every Monday. It reads its memory as in any conversation, does its task, and leaves you what
it did: its report, and a **drop-off** for what it is not allowed to write into its memory on its
own. When you come back, it opens the conversation on that report: what was done, what failed, what
is waiting for your decision. Then it integrates with you.

- **Nobody is watching, so it does less**, not more: a run without you earns it no points, it drops
  off instead of rewriting its memory until you have opened that right for it, and at the slightest
  doubt it falls back to the drop-off.
- **Two modes, not to be confused.** Without a computer: computer off, with Claude's scheduled tasks
  in the cloud and a shared folder (Google Drive). On the computer: computer on and app open, with
  Codex automations, still on trial.
- **Create the task from one of the agent's own conversations**, never from another one: that is
  where it will run, with its memory.
- **Setup**: [`INSTALLATION.md`](INSTALLATION.md), step 7, after a first week, with four trials
  before trusting it with a real night.

### A team of agents and its coordinator

If you have several agents, one per job (email sorting, scheduling, support), one of them can
**coordinate** the others, its **members**. On each pass, it reads each member's report, and nothing
else, and gives you a briefing: who did not run, who is out of date, who is waiting for your
decision, what is urgent.

- **It never reads their memory, and never writes to it.** Each member stays in charge of its own
  folder, and publishes only its report.
- **Restarting a member is earned.** A member did not run: at first, the coordinator offers to
  restart it. Then, member by member and grade after grade, you can open the right for it to restart
  the member on its own and run a test task, then to suspend and reactivate its task, then to edit
  the task's text. Never to delete it, and never to touch its own instructions.
- **A restart is the only instruction from another agent that a member accepts**, and only from its
  coordinator. It can make the member redo its task, or focus on it; it can neither extend it nor
  open anything for it.
- **Your decisions go through the coordinator, if you want.** Rather than going from conversation to
  conversation, you open a **decision channel**: each member's questions go up to the coordinator,
  you decide once in its conversation, it copies your decision word for word to the member, which
  applies it. It relays, it does not decide.
- **Entrusting it with an instruction can be delegated**, member by member and on both sides: its
  instruction then counts as yours for the member's work (what to do, when), never for what the
  member is allowed to do. The questions it raises go up to the coordinator, and to it alone. You
  withdraw it with a word.
- **A view of the whole team.** The coordination view puts on one page the decisions each agent is
  waiting for, the deadlines, the autonomy requests, and one line per agent. An "ok" box prepares the
  sentence to paste into the coordinator's conversation: it decides nothing for you. An agent can
  also join the team **read-only**, to be seen without being restarted.
- **A single level**: a coordinator does not coordinate other coordinators.
- **It has run**: on 04/10/2026, a coordinator restarted a late member on its own, with the computer
  off, and the member returned its report stating who had restarted it.
- **Setup**: ask the chosen agent to "poser le module équipe de compagnon" (set up compagnon's team
  module) ([`INSTALLATION-ASSISTEE.md`](INSTALLATION-ASSISTEE.md), "À part : poser le module
  équipe"). Each member must then learn who coordinates it: the agent gives you a sentence to paste
  into a conversation of each member.

### Two agents on the same work: the pair

Two agents can work together, one **pilots**, the other **executes**: a coding agent and its
reviewer, one agent that prepares and another that sends. You need two separate projects, each with
its own memory, and each must be able to read the other's folder (same shared storage, for
example).

- **Each writes at home and reads at the other's.** Each agent publishes in its own **exchange
  folder**, one subfolder per colleague, and reads at the other's only what is addressed to it. Never
  its memory, never the rest of its project.
- **A mission states the evidence it expects.** The pilot requests it, the executor delivers it, the
  pilot reviews it. That review is a peer's opinion, not yours: it grants nothing.
- **A brake**: three refusals in a row stop the mission and bring it to you. A closed mission is
  filed away, nothing is erased. If the pilot finds a fundamental mistake in the executor's work, it
  opens a correction mission: the executor corrects it at home.
- **The pace is adjustable**: a light scheduled task can pick up the exchanges between two passes,
  without rereading the whole memory.
- **Setup**: in a conversation of each of the two agents, ask to "poser une paire compagnon" (set up
  a compagnon pair) ([`INSTALLATION-ASSISTEE.md`](INSTALLATION-ASSISTEE.md), "À part : poser une
  paire").

### Handing off heavy reading: sub-agents

On a tool that offers them, the agent can hand a long, mechanical reading to a **sub-agent**, often
on a cheaper model: sorting hundreds of messages by sender, condensing a long file, extracting a
fact from a series of documents.

- **Never a write, never a judgment, never its memory.** The sub-agent reads and reports, each fact
  with its source. The agent checks what comes back before using it: it is a lead, not a fact.
- **Nothing to install**: each tool's sheet says whether it offers any and which ones. This is not
  an autonomy: no grade, no line in the register. You close it with a word if you do not want it.

---

## The problem

Your agent is competent and amnesic. You correct it, it understands, and in the next session it
does it again. The work you put into correcting it accumulates nowhere.

Existing memories retain **facts**: your first name, your tech stack, your preferences. What you
need are **judgments**: what to check before asserting, which deadline is realistic, what must never
be promised to a client.

And a second thing is missing: nothing limits what the agent is allowed to do. It has your access,
so it can write, send, delete. The only thing stopping it is your vigilance, every single time.

## What compagnon does

It gives the agent a **decision brain** reread at every session, and an **autonomy ladder** that
only goes up on a dated decision from you.

In practice, after a few weeks of real use:

- a playbook of learned rules, each with its origin, its score and its maturity;
- a mistake log that names root causes, files each mistake into a family (design, verification,
  misalignment) to see what repeats, and that **blocks** promotions as long as a mistake stays open;
- concrete cases, reusable by analogy;
- a dashboard of the current state, where each point to decide carries the agent's recommendation;
- a capability catalog where each opening carries your name and its date;
- **periodic evaluations**, skill by skill, from intern to expert: the agent brings them back when
  due and prepares its file, you grant the grade. The review happens even if you do not think of it;
- **operating procedures** for the technical chains nobody else documents, with their autonomy level
  and their expiry date;
- and, if you need one, an **outgoing report**: the only file readable from outside, by you in thirty
  seconds or by an agent that coordinates several of your instances;
- **work without you**, optional: at a fixed time, the agent does its task, drops off what it is not
  allowed to write on its own, and reports to you when you return (see "Going further");
- if you have several agents, an optional **team module**: one of them reads the others' reports,
  tells you who did not run or is waiting for your decision, and offers to restart them. It never
  reads their memory, and restarting on its own is an autonomy it earns, agent by agent. You can also
  route all your decisions through it, and see everything on one page (see "Going further");
- an optional **pair**, for two agents working together: each writes at home, the other comes to
  read (see "Going further").

**It belongs to no tool.** The memory is the same under Claude or under Codex: one entry point per
tool, a sheet saying what each one can and cannot do, and identical behavior everywhere. What gets
proposed, executed or validated does not depend on the tool. Gemini has its slot, not tried yet.

And if text files wear you out, an optional **reading screen**: a page you open with a double-click,
with nothing to install, which shows at the top what is waiting for your decision, with the agent's
recommendation. With a coordinator, a second page, the **coordination view**, shows the whole team.
Neither replaces anything nor writes anything. An instance without them works exactly the same.

## What it is not

It is not a mechanical guarantee. The agent writes its own rules and scores itself. The method does
not make complacency impossible, it makes it **visible** to whoever rereads. It assumes you
reread.

Read [`DOCTRINE.md`](DOCTRINE.md) before trusting your agent with real work, and in particular its
section "Ce que compagnon ne prétend pas" (what compagnon does not claim). It is the document that
decides whether the method suits you.

## Who it is for

A solo operator or a small team who works every day with an agent on a real job, and is tired of
explaining the same thing again. You have to accept two things: rereading what the agent writes, and
granting autonomy yourself, one notch at a time.

## What is in the repository

| Path | Contents |
|---|---|
| `DOCTRINE.md` | **The method.** The principles, what it does not claim, and why it is text |
| `INSTALLATION.md` | How to install by hand, and the step that makes installations fail |
| `INSTALLATION-ASSISTEE.md` | The procedure the agent follows when asked to install (method 1). Written for it, not for you |
| `MIGRATIONS.md` | How a running instance catches up with a new version, with or without a local repository |
| `CHANGELOG.md` | The version history, **the only source of the version number** |
| `LICENSE` | CC BY 4.0, and exactly what the license covers |
| `PUBLICATION.md` | The writing rules for the template, for whoever evolves it |
| `FORMAT.md` | The part of the format that the reading screen interprets, so what you do not break without knowing |
| `template/` | The canonical template: the sterile files, to instantiate, including `template/hotes/`, one short sheet per tool the agent runs in (Claude, Codex, Gemini), and `template/noyau/`, the modules the agent reads only when it needs them (work without a computer, coordination, pair, sub-agents…) |
| `entrees/` | The entry points `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, to put at the root of the project: the file each tool loads at startup |
| `hotes/` | The service guides: where the agent works and what starts it when you are not there, service by service (Google Drive, Claude's scheduled tasks, Codex automations on trial). Copied into `procedures.md` when work without the operator is set up |
| `ecran/` | The views, **optional**, to open with a double-click: the screen of one instance (`compagnon.html`) and the coordination view of a team (`coordination.html`) |

> `template/` is written **from the doctrine**, never copied from an instance in operation: no
> client data can end up in it. Only the "Du gabarit" (from the template) part of the sheets in
> `template/hotes/` reports what instances have observed about a tool, with no name or data, and with
> the date. The areas to fill in are marked, and each file carries a **fictional** example flagged as
> such, to delete at the first real case.

## Status

Before 1.0.0. The doctrine is drawn from instances in real operation at WEBDIGIT srl, under Claude,
and on trial under Codex since October 2026. Some doctrine questions remain open, listed at the end
of `DOCTRINE.md`: they will be settled before 1.0.0.

**The current version number is read in [`CHANGELOG.md`](CHANGELOG.md) and in the git tags, and
nowhere else.** No other file duplicates it, this one included: that is compagnon's P7 applied to
the repository itself, after seeing it diverge in a single day.

## License

**Creative Commons Attribution 4.0 International (CC BY 4.0).** See [`LICENSE`](LICENSE).

You may read, copy, adapt and redistribute this method, **including commercially**, provided you
credit WEBDIGIT srl and give a link to the license.

**What you write in your instance belongs to you.** The rules your agent learns, your recorded
mistakes, your cases and your autonomy decisions are not covered by this license. Instantiating the
template does not oblige you to publish anything, and places no obligation on your daily work.
Attribution only concerns redistributing or adapting the **method itself**.
