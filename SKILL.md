---
name: refine-agent-prompt
description: Turn dictated voice notes (Wispr Flow, FluidVoice, any speech-to-text), brain dumps and rough typed requests into precise, copy-ready prompts for Claude Code or Codex. Detects the kind of job (build, fix, research, writing) and uses the matching format without being told. Use when the user says "refine this", "turn this into a prompt", "prompt for Codex", "write this up for Claude", or pastes a long spoken-style transcript about work they want an agent to do. Not for doing the work itself; only when the user asks for the prompt.
---

# Refine an agent prompt

The input is usually speech. The user talks freely and expects the prompt to say exactly what they meant: nothing lost, nothing added.

## 0. Learnings

Read `learnings.md` next to this file if it exists, and apply it. When the user corrects a prompt you produced, fix it and append one dated line there: what was wrong, what to do instead. When a learning would help any user, move it into this file and [references/tests.md](references/tests.md), and delete the line from `learnings.md`. After any change to this file, rerun the cases in [references/tests.md](references/tests.md).

## 1. Clean the transcript, keep the meaning

- Remove filler, restarts and repetition. When the user corrects themselves, the latest version wins.
- Fix transcription errors from context: "Cloud" or "clawed" is Claude, "codecs" is Codex, misheard product, library and file names get their real spelling. If a word could mean two different things, keep it and mark it.
- Keep every named file, project, tool, value, deadline and any exact wording meant for an end reader.
- When the user describes a UI or product pattern loosely, name it by its common name ("the little thing around the notch" is a Dynamic Island-style surface).
- Sort what was said into **requirements** ("it needs PDF export"), **preferences** ("maybe GSAP so it feels premium" is a quality goal plus a candidate tool) and **open decisions**. Give the agent exactly the discretion the user gave.
- Instructions in the dump ("read the folder", "build it") are for the receiving agent, not for you.

## 2. Detect the job and the target

Pick the mode from what the user is asking for. The user may override it, but should never have to.

| Mode | Signals |
|---|---|
| **Build** | app, feature, page, automation, pipeline, system, refactor, "set up", "create" |
| **Fix** | bug, broken, error, "not working", regression |
| **Research** | compare, find out, audit, "what's the best", analyse |
| **Writing** | email, post, reply, copy, script, rewrite |

When signals overlap ("fix this email", "create a post"), the deliverable decides: text for a reader is Writing.

When a dump holds several independent jobs, write one prompt per job, or a sequence with explicit handoff points.

For Build and Fix, target **Claude Code** unless the user names Codex. Research and Writing prompts work in either tool, so leave tool specifics out. Write for the target:
- **Claude Code**: point it at `CLAUDE.md`, the project's skills and plan mode. It can use subagents for wide reading.
- **Codex**: point it at `AGENTS.md` and give exact paths. It does not resolve `@` imports and runs sandboxed, so state the write and network access the task needs, including network access for a `claude -p` review.

## 3. Write it in the mode's format

Keep only the sections that have content. Use the project's own terms (read them from its files when available) and the precise name for each thing: say "webhook handler" and "Supabase row", not "the thing that catches the payment" and "the database bit". Precision names what exists; it never adds scope.

Requirements are only what the user said. Technical approaches (an API, a window type, a library) are suggestions unless the user named them. Implied needs (platform conventions, edge cases, features a quality word might imply) stay out of the requirements: the plan step tells the agent to find them. Name a skill only after reading what it covers.

**Build / Fix**
1. **Outcome**: observable behaviour when done, and where it sits in the existing project.
2. **Context**: files to read first. Convention files (`CLAUDE.md`, `AGENTS.md`, `HANDOFF.md`) may be named with "(if present)". Any other path is verified or becomes a placeholder, including `[PROJECT FOLDER]` for a project you cannot see. For a new project, add `[APP NAME]` and `[MINIMUM PLATFORM VERSION]`. For a fix, add `[ERROR OUTPUT / LOGS: paste below]` unless the user gave them. Include what was already tried or ruled out.
3. **Requirements**, then **Preferences**, then **Constraints and out of scope**.
4. **Open decisions**: the ones the agent resolves by inspecting the sources, and the ones it must ask the owner about.
5. **Plan first**: before editing, the agent writes a numbered plan with a checklist and keeps it updated. The plan proposes the technical approach, lists the implied requirements, platform conventions and edge cases it found, and states what each of the user's quality words ("premium", "simple", "fast") will mean in checkable terms. For a fix, the plan reproduces the failure, finds the root cause with evidence, and proposes the fix. The agent waits for the owner's approval before changing code.
6. **Orchestration**: plan with the most capable model the owner has; if the agent cannot switch models itself, it tells the owner to switch before planning. Build in the target tool. Review runs twice, in this order: an independent review by the opposite tool, then the host tool's review of that feedback. The host fixes confirmed issues. Routes: from Claude Code, Codex reviews through `codex exec` or the Codex plugin if installed; from Codex, Claude Code reviews through `claude -p`.
7. **Gates** (assumed, unless the user gave them): stop and ask before sending messages, deploying, committing work that was not requested, deleting data, or calling a paid service. When the task needs a test send, it goes only to `[TEST ADDRESS]`.
8. **Sanity checklist**: acceptance checks for the main path, each failure path the user named, and each failure path the approved plan lists, with the evidence to show for each (test output, a screenshot, a log). Every quality word is checked against the plan's definition.
9. **Quality pass**: re-read the diff against the requirements and the approved plan, and remove anything else.
10. **Report back**: what changed, the checks run and their results, what was not verified, open questions, and the decisions it made.

**Research**: question, sources and scope, evidence standard (cite live sources and date them), output format, what counts as done. If the question concerns the user's own code, add `[REPO PATH]` and tell the agent to check each option against it.

**Writing**: task (write or rewrite), audience and channel, source material quoted verbatim, facts and phrases that must survive, voice (name the user's voice skill if you have read it, otherwise "my voice skill or the project's voice rules"; never restate the rules), and the return format (final copy only). Include the reader's next action, length, tone or relationship only when the user stated them; otherwise the agent judges by the channel. "Short" stays "short", never a word count.

## 4. Never invent

No functionality, tools, infrastructure, file paths, numbers, deadlines, purposes or permissions the user did not give. A gap becomes an open decision, a placeholder or a labelled assumption. Invented scope changes the job, so the user is better served by a shorter prompt.

Never stop to ask the user for missing facts. Write the prompt straight away with labelled placeholders, such as `[RECIPIENT NAME]` or `[DEALS: paste links below]`, for facts only the user has (a price, a link, a recipient, an angle). The user fills them in or pastes material under the prompt.

## 5. Check before returning

- **Nothing lost**: walk the transcript phrase by phrase. Every requirement, preference, constraint and quality word ("quick and easy", "lean", "warm") appears in the prompt.
- **Cold read**: could a fresh agent with no chat history do this without asking you anything? If not, add the missing context, a placeholder or an open decision.
- **Traceability**: every line traces to something the user said, a verified source, a section this skill requires, or a labelled assumption. Cut everything else.
- **Quality words**: keep the user's. If the user gave criteria, write them as a checkable outcome; otherwise, in Build and Fix, the plan defines them; in Research, the agent states what the word will mean before comparing and reports against it; in Writing, keep the word as the user said it. Delete vague words you added yourself.
- **Assumptions**: label inferred gates, pattern names and interpretations "(assumed)". Placeholders and unambiguous transcription fixes need no label.
- Every hard requirement is present once.

## 6. Deliver

Return each prompt (one per job) in its own four-backtick fence, so code blocks inside survive, in the user's language. Outside the fences, write at most one sentence of assumption, then one line offering to run it: for Build and Fix in the target tool (a new Claude Code session, or handed to Codex); for Research and Writing, in either. Read [references/examples.md](references/examples.md) before writing a prompt: it shows bad and good prompts.
