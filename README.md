# Claude PM Skills

*[Version française](README.fr.md)*

Skills that make Claude do project and product management work: auditing an
idea before anyone builds it, turning a transcript into a backlog, keeping a
project's checklist honest, writing minutes people actually act on.

They come from a working practice, so they carry opinions. That is the point:
a skill that refuses to take a position produces text nobody reads.

🔴 **They are written to work for anyone.** Where a skill needs to know about
your organisation, your product or your client, it asks you at the moment it
runs. None of them carries someone else's context, and none of them assumes
your industry.

## The skills

| Skill | What it does | Fires on |
|---|---|---|
| **[`product-idea-audit`](skills/product-idea-audit/)** | Stress-tests a product idea against the real market, then expands it. Seven lenses that the idea has to survive, six creative moves, and a verdict that is allowed to be "kill" | *"is this a good idea"*, *"should we build this"*, *"poke holes in this"*, comparing several ideas before committing |
| **[`backlog-scanner`](skills/backlog-scanner/)** | Turns a transcript into backlog candidates written as user stories, and routes everything that is really a bug, a task or a document to where it belongs instead | *"backlog scan"*, *"extract backlog items"*, handing over a meeting transcript |
| **[`weekly-watch`](skills/weekly-watch/)** | Produces a weekly market briefing where every item is verified against a primary source and says what it changes for the reader's roadmap | *"run the watch"*, *"what happened this week in X"*, a standing weekly briefing |
| **[`action-tracker`](skills/action-tracker/)** | Pulls out of a conversation everything the user committed to, including what they promised inside a document they wrote, and flags every field nobody stated rather than guessing it | *"my actions"*, *"what did I commit to"*, *"my todo from this chat"* |
| **[`meeting-minutes`](skills/meeting-minutes/)** | Turns a transcript into minutes that survive the room: decisions kept apart from the actions that execute them, settled limitations kept out of the risk table, and a pass that catches the product name nobody actually said | *"write up this meeting"*, *"minutes"*, handing over a recording transcript |

## Installing one

**Claude Code**, for yourself everywhere:

```bash
git clone https://github.com/romain-nicod/claude-pm-skills.git
cp -R claude-pm-skills/skills/product-idea-audit ~/.claude/skills/
```

**Claude Code**, for one repository, so that everyone working in it gets the
same skill with no setup:

```bash
cp -R claude-pm-skills/skills/product-idea-audit .claude/skills/
```

**claude.ai**: zip the skill's folder and upload it in Settings, under
Capabilities.

A skill only runs from a `skills/` directory Claude reads. Copying the
`SKILL.md` on its own leaves its `references/` behind, and the skill will
quietly work at half strength.

## What is in a skill

`SKILL.md` carries the method and the front matter that tells Claude when to
fire. `references/` carries what the method needs but should not be loaded on
every run: full question sets, briefing templates, worked detail. Claude reads
those when the workflow tells it to.

## Licence

[CC BY-SA 4.0](LICENSE). Reuse it, adapt it, sell what you build with it,
and share what you adapt on the same terms. Keep the credit visible, as
[`NOTICE`](NOTICE) explains. Earlier versions keep the licence they were
released under; `NOTICE` says which.
