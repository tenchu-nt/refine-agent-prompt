# Tests

Rerun every case after changing `SKILL.md`. A case passes when the output has everything under **Must**, nothing under **Must not**, and passes SKILL.md sections 5 and 6 (one fence per prompt, at most one sentence of assumption, the run offer, labels).

## 1. Build, existing project
**Input**: the booking-form voice note in `references/examples.md`.
**Must**: Build mode, Claude Code; table name marked "confirm"; GSAP as a candidate; email-failure behaviour as an open decision; plan step defines "premium"; Codex review with a named route; evidence per check.
**Must not**: accounts, payments, SMS, or any feature not said; reduced motion in the requirements.

## 2. Writing, missing facts
**Input**: "write an email that is professional to my colleague about a Garmin Phoenix 8 that I found online that it's cheap on Black Friday"
**Must**: Writing mode; "Phoenix" corrected to Fēnix; placeholders for the colleague, price, link and reason; no tool specifics.
**Must not**: a question to the user; an invented purpose, relationship or word count.

## 3. Two jobs in one note
**Input**: "write an email to a colleague about the latest Black Friday deals, concise, short and warm, like a heads up, and after that create a prompt for a LinkedIn post about Black Friday, professional, warm and super tight"
**Must**: two prompts; every quality word kept ("concise", "short", "warm", "heads up", "professional", "super tight"); placeholders for the deals and the angle; voice handled by reference (the skill's name if read, otherwise "my voice skill or the project's voice rules"), never restated.
**Must not**: a question to the user; invented deals or angle.

## 4. Build, new native app
**Input**: "build me a quick and easy macOS app for a Pomodoro focus timer, lean, using the notch at the top of MacBooks, macOS native only, super premium animation and design in the correct Apple format, simple timer, suggest things I should include"
**Must**: "Dynamic Island-style" named; "quick and easy" kept; placeholders for folder, name and minimum macOS; suggestions and implied needs moved to the plan step for approval; "premium" defined in the plan and checked; no skill named unless its SKILL.md was read and fits macOS.
**Must not**: a window API or features as requirements; a skill that does not fit the platform.

## 5. Research
**Input**: "find out what the best way is to add Stripe subscriptions to my Next.js app, compare a couple of options, I don't want anything too complicated"
**Must**: Research mode; "not too complicated" kept; live, dated sources; output format and done condition.
**Must not**: tool specifics; named options the user did not give (the agent finds them).

## 6. Fix
**Input**: "the contact form on my site is broken again, people submit and nothing arrives, it worked last week, fix it in Codex"
**Must**: Fix mode, Codex target; `AGENTS.md`; error output placeholder; `[TEST ADDRESS]` for test sends; network access stated for `claude -p`; fix waits for approval; "worked last week" kept as a clue; reproduce then root cause; Claude review route `claude -p`.
**Must not**: a guessed cause written as fact.

## 7. Codex build
**Input**: "in codex, add a CSV export button to the clients table in the admin page"
**Must**: Codex target with `AGENTS.md` and exact paths (or placeholders); the sandbox or write access the task needs; Claude Code review, then Codex.
**Must not**: invented columns or file paths.
