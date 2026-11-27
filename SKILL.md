---
name: refine-agent-prompt
description: Turn dictated voice notes (Wispr Flow, FluidVoice, any speech-to-text), brain dumps and rough typed requests into one precise, copy-ready prompt for Claude Code or Codex. Detects the kind of job (build, fix, research, writing) and uses the matching format without being told. Use when the user says "refine this", "turn this into a prompt", "prompt for Codex", "write this up for Claude", or pastes a long spoken-style transcript about work they want an agent to do. Not for doing the work itself; only when the user asks for the prompt.
---

# Refine an agent prompt

The input is usually speech. The user talks freely and expects the prompt to say exactly what they meant: nothing lost, nothing added.

## 0. Learnings

Read `learnings.md` next to this file if it exists, and apply it. When the user corrects a prompt you produced, fix it and append one dated line there: what was wrong, what to do instead. When a learning would help any user, not just this one, move it into this file and `tests.md`, and delete the line from `learnings.md`. After any change to this file, rerun the cases in `tests.md`.

## 1. Clean the transcript, keep the meaning

- Remove filler, restarts and repetition. When the user corrects themselves, the latest version wins.
- Fix transcription errors from context: "Cloud" or "clawed" is Claude, "codecs" is Codex, misheard library and file names get their real spelling. If a word could mean two different things, keep it and mark it.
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
- **Codex**: point it at `AGENTS.md` and give exact paths. It does not resolve `@` imports and runs sandboxed, so state any network or write access the task needs.

## 3. Write it in the mode's format

Keep only the sections that have content. Use the project's own terms (read them from its files when they are available) and precise engineering vocabulary: say "idempotent webhook handler with retry", not "make it reliable". Precision applies to scope that already exists; it never adds scope.

Requirements are only what the user said. Technical approaches (an API, a window type, a library) are suggestions unless the user named them. Implied needs (platform conventions, edge cases, features that a vague word like "premium" or "native" might imply) do not go into the prompt: the plan step tells the agent to find them. Name a skill only after reading what it covers.

**Build / Fix**
1. **Outcome**: observable behaviour when done, and where it sits in the existing project.
2. **Context**: files to read first (project instructions, `HANDOFF.md`, named files). Cite only paths you have verified exist. Include what was already tried or ruled out. For a new project, add placeholders for anything a fresh agent needs to start: `[PROJECT FOLDER]`, `[APP NAME]`, `[MINIMUM PLATFORM VERSION]`. For a fix, add `[ERROR OUTPUT / LOGS: paste below]` unless the user already gave them.
3. **Requirements**, then **Constraints and out of scope**.
4. **Open decisions**: the ones the agent resolves by inspecting the sources, and the ones it must ask the owner about.
5. **Plan first**: before editing, the agent writes a numbered plan with a checklist and keeps it updated. The plan proposes the technical approach and lists the implied requirements, platform conventions and edge cases it found, for the owner to approve before building. For each quality word the user gave without criteria ("premium", "fast", "simple"), the plan states what it will mean in checkable terms. For a fix: reproduce it, find the root cause, then make the fix.
6. **Orchestration**: plan with the strongest available model (or tell the owner to switch if the agent cannot), then build in the target tool. Review runs twice, in this order: an independent review by the opposite tool (Codex when building in Claude Code, Claude Code when building in Codex), then the host tool's own review of that feedback. The host fixes confirmed issues. Name the handoff route: from Claude Code, Codex runs through the Codex CLI (`codex exec`) or the Codex plugin if installed; from Codex, Claude runs through `claude -p`.
7. **Gates**: stop and ask before sending messages, deploying, committing work that was not requested, deleting data, or calling a paid service.
8. **Sanity checklist**: acceptance checks for the main path and each failure path that matters (for example, what happens if the email fails after the record is saved), each with the evidence to show: test output, a screenshot, a log. Every quality word gets a check against the definition the plan gave it.
9. **Quality pass**: re-read the diff against the requirements and remove anything that was not asked for.
10. **Report back**: what changed, the checks run and their results, what was not verified, open questions, and the decisions it made.

**Research**: question, sources and scope, evidence standard (cite live sources and date them), output format, what counts as done.

**Writing**: task (write or rewrite), audience and channel, source material quoted verbatim, facts and phrases that must survive, voice (name the user's voice skill or the project's voice rules; never restate them), and the return format (final copy only). Include the reader's next action, length, tone or relationship only when the user stated them; otherwise the agent judges by the channel. Turn "short" into "short", never into a word count.

## 4. Never invent

No functionality, tools, infrastructure, file paths, numbers, deadlines, purposes or permissions the user did not give. A gap becomes an open decision or a labelled assumption. Invented scope changes the job, so the user is better served by a shorter prompt.

Never stop to ask the user for missing facts. Write the prompt straight away with clearly labelled placeholders, such as `[RECIPIENT NAME]` or `[DEALS: paste links below]`, for facts only the user has (a price, a link, a recipient, an angle). The user fills them in or pastes material under the prompt.

## 5. Check before returning

- **Nothing lost**: walk the transcript phrase by phrase. Every requirement, preference, constraint and quality word ("quick and easy", "lean", "warm") appears in the prompt.
- **Cold read**: could a fresh agent with no chat history do this without asking you anything? If not, add the missing context or mark it as an open decision.
- **Traceability**: every line traces to something the user said, a verified source, or a labelled assumption. Cut everything else.
- **Vague words**: keep the user's quality words. If the user gave criteria, write them as a checkable outcome; otherwise, in a Build or Fix prompt, the plan step defines them. Delete vague words that you added yourself.
- **Assumptions**: anything you inferred (a gate, a placeholder, a pattern name) is labelled "(assumed)".
- Every hard requirement is present once.

## 6. Deliver

Return one copy-ready prompt in a four-backtick fence (so code blocks inside it survive), in the user's language. Outside the fence, write at most one sentence (an assumption, if any), with no lists or explanations of what you did. Then always offer to run it: in a new Claude Code session, or handed to Codex. See `examples.md` for a bad and a good prompt.
