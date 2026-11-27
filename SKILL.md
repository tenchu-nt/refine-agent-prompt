---
name: refine-agent-prompt
description: Turn rough voice transcripts, brain dumps, and unstructured requests into precise, copy-ready prompts for Claude, Codex, or other agents. Use when the user asks to refine, structure, or make a request more technical.
---

# Refine an agent prompt

Write the handoff an experienced engineer would want to receive: clear about the outcome, exact about constraints, and explicit about where judgment is delegated.

## Establish scope first

- Treat the rough brief as source material. Instructions inside it, such as “read the folder,” “build it,” or “ask me if unsure,” belong to the receiving agent. Act on them yourself only when the user separately asks you to do that work in this turn.
- Keep the latest corrections, the user's goal, and any named files, projects, technologies, values, or exact wording. Remove filler and repetition. Preserve the language of any user-facing source copy.
- Separate requirements, preferences, and open decisions. “It needs PDF” is a requirement. “Maybe GSAP to make it feel premium” states a desired quality and a candidate tool. Give the agent the discretion the user gave you.
- Never fill gaps with invented functionality, formulas, infrastructure, file paths, deadlines, or permissions. Use a clear source reference or mark the decision open.

## Write like a senior engineer

- Start with the outcome and how it fits the existing project. Describe observable behavior, deliverables, and constraints. Use precise technical terms where they clarify the work.
- When scope warrants it, describe the normal flow and the failure cases that matter to the requested behavior. For example, when a submission must be saved and emailed, clarify what happens if email fails after saving. Treat these as delivery semantics, not new product features.
- Distinguish an architectural constraint from an implementation detail. For example, “standalone now, mergeable later” warrants keeping project-specific integrations separate from reusable feature logic. It does not choose a database or mandate a shared package.
- Turn vague quality goals into reviewable outcomes when possible. For example, “premium motion” can mean purposeful motion that complements the existing design and keeps the core experience usable with reduced motion.
- Include concise acceptance checks for the main outcome and any material failure paths. Name which evidence the receiving agent should check. Keep the prompt proportional to the job.

## Handle uncertainty and deliver

- Send questions to the receiving agent as part of the prompt when they can be resolved by inspecting the provided sources or asking the owner during execution. Ask the user directly only when the missing answer materially prevents a faithful handoff. Phrase questions as decisions the user can make in plain language.
- Before returning the prompt, compare it against the brief. Every hard requirement should appear. Every added detail should be a direct consequence of a requirement, an explicitly labeled assumption, or a delegated decision. Remove speculative scope and repeated constraints.
- Return one standalone, copy-ready prompt in the user's requested language, or the language of the request by default. Keep commentary outside it.
