# refine-agent-prompt

You talk, it writes the prompt. A skill for Claude Code and Codex that turns a dictated voice note (Wispr Flow, FluidVoice, any speech-to-text) or a rough brain dump into a precise, copy-ready prompt. It keeps everything you said and adds nothing you didn't.

It works out the kind of job on its own:

- **Build and Fix**: outcome, context, requirements, open decisions, a plan the agent writes first, cross-review between Claude Code and Codex, stop-and-ask gates, a sanity checklist with evidence, a quality pass, and a report back.
- **Research**: the question, sources, evidence standard, output format and when it's done.
- **Writing**: audience, the facts and phrases that must survive, voice, and final copy only.

Anything only you know becomes a labelled placeholder, like `[RECIPIENT NAME]`, so it never stops to ask you questions.

## Install

Download `refine-agent-prompt.zip` from the [latest release](https://github.com/tenchu-nt/refine-agent-prompt/releases/latest) or [otomaticdigital.com](https://otomaticdigital.com/guide-downloads/refine-agent-prompt.zip) and unzip it.

- **Claude Code**: move the `refine-agent-prompt` folder into `~/.claude/skills/`.
- **Codex**: move it into `~/.codex/skills/`. If you use both tools, keep one copy in `~/.claude/skills/` and link it into Codex:

  ```bash
  ln -s ~/.claude/skills/refine-agent-prompt ~/.codex/skills/refine-agent-prompt
  ```

- **Claude in the browser** (paid plans, with code execution on): upload the zip, without unzipping it, under Customize, then Skills.
- **ChatGPT or anything else**: paste `SKILL.md`, then your transcript.

## Use

Type `/refine-agent-prompt` and paste or dictate what you want. You get one prompt per job, plus an offer to run it.

## Files

- `SKILL.md`: the skill.
- `references/examples.md`: bad and good prompts, which the skill copies.
- `references/tests.md`: seven cases. Rerun them after you change `SKILL.md`.
- `learnings.md` (created locally, never shared): your own corrections. The skill reads it on every run.
