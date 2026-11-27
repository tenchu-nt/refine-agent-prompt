# Examples

## Build

**Voice note (as transcribed)**

> ok so um I want a booking form on the studio site, the Next.js one, people pick a class and a time and it saves to the Supabase table we already have, classes I think, and it emails them a confirmation. Use Resend, we have the key. Uh maybe some animation, GSAP or whatever, so it feels premium. Build it in Claude Code and then get Cloud, no, Codex to review it. Oh and it has to work on mobile, that's most of the traffic.

**Bad**

````text
Build a premium, robust booking system for the studio website. Use Next.js, Supabase and Resend.
Add user accounts so people can manage bookings, an admin dashboard, Stripe payments and SMS
reminders. Use GSAP for smooth animations everywhere, respecting prefers-reduced-motion. Make
sure it's clean and well tested.
````

What's wrong with it: it invents accounts, a dashboard, Stripe and SMS. It turns "maybe GSAP" into a mandate, and puts an implied need (reduced motion) in the requirements instead of leaving it to the plan. "Robust" and "clean" were added by the writer, and "premium" is never defined or checked. There's no context, failure handling, review route or report back.

**Good**

````text
Outcome: a booking form on the studio site (existing Next.js app). A visitor picks a class and a
time slot and submits. The booking is saved to the existing Supabase table and a confirmation
email is sent through Resend.

Context: read CLAUDE.md and the app's existing form and Supabase code first. The table is
probably `classes`; confirm its name and schema before writing queries. A Resend key already
exists; find where the project stores it before using it.

Requirements:
- Class and time-slot selection, then a submit that saves the booking.
- A confirmation email to the visitor through Resend.
- Works on mobile (most traffic is mobile).

Preferences: animation that makes the form feel premium. GSAP is a candidate, not a requirement.

Open decisions (ask me): what the visitor sees if the booking saves but the email fails.

Plan first: before editing, write a numbered plan with a checklist and keep it updated. In it,
propose the technical approach, list the implied requirements and edge cases you find, and say
what "premium" will mean in checkable terms. Wait for my approval before building.

Orchestration: plan with the most capable model I have (tell me to switch if you cannot), build in Claude
Code, then Codex runs an independent review (`codex exec` or the Codex plugin), Claude Code
reviews that feedback, and confirmed issues get fixed.

Gates (assumed): stop and ask before sending messages, deploying, committing work I did not ask for, deleting data,
or calling a paid service. Test emails go only to [TEST ADDRESS].

Sanity checklist (show the evidence for each):
- A booking saves a row (show the row).
- The confirmation email arrives (show the Resend log).
- If the email fails after the save, the result matches what I decided (log or test output).
- Each failure path the approved plan lists behaves as planned.
- The form works on a phone-width screen (screenshot).
- The animation meets the plan's definition of premium (screen recording).

Quality pass: re-read the diff against the requirements and the approved plan; remove anything else.

Report back: files changed, checks with their results, what was not verified, open questions,
and the decisions you made.
````

## Writing with missing facts

**Voice note**: "write a professional email to my colleague about a Garmin watch I found cheap for Black Friday"

**Bad**: stopping to ask "who's it to and what's the link?", or filling the gaps with an invented purpose ("so they can buy before it ends"), relationship ("we know each other") and a word limit.

**Good**: write the prompt at once and leave labelled placeholders for the gaps: `[COLLEAGUE NAME]`, `[PRICE]`, `[LINK]`, `[WHY I'M SENDING IT]`.

## Writing

**Voice note**

> rewrite this email to the venue guy, Tom, too long, I just want to say we're still on for the 12th, can he confirm the projector, and that I'll send the slides Friday. Keep it short, friendly, not salesy.

**Bad**: "Write a professional email to Tom confirming the event details, thanking him for his partnership and outlining next steps." It adds a thank-you and "partnership", loses the 12th, the projector and Friday, and gives no sense of length.

**Good**

````text
Rewrite the email below to Tom (venue contact). Keep these three points, in this order:
1. We're still on for the 12th.
2. Can he confirm the projector?
3. I'll send the slides on Friday.

Short, friendly, not salesy. Follow my voice skill or the project's voice rules if there are any.
Add nothing beyond those points. Return the final email only.

Original email:
[PASTE ORIGINAL EMAIL]
````
