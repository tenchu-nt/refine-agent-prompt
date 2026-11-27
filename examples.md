# Examples

## Build

**Voice note (as transcribed)**

> ok so um I want a booking form on the studio site, the Next.js one, people pick a class and a time and it saves to the Supabase table we already have, classes I think, and it emails them a confirmation. Use Resend, we have the key. Uh maybe some animation, GSAP or whatever, so it feels premium. Build it in Claude Code and then get Cloud, no, Codex to review it. Oh and it has to work on mobile, that's most of the traffic.

**Bad**

````text
Build a premium, robust booking system for the studio website. Use Next.js, Supabase and Resend.
Add user accounts so people can manage bookings, an admin dashboard, Stripe payments and SMS
reminders. Use GSAP for smooth animations everywhere. Make sure it's clean and well tested.
````

What's wrong with it: it invents accounts, an admin dashboard, Stripe and SMS. It turns "maybe GSAP" into a mandate. "Premium", "robust" and "clean" can't be checked. There's no context, no failure handling, no review order, and no report back.

**Good**

````text
Outcome: a booking form on the studio site (existing Next.js app). A visitor picks a class and a
time slot and submits. The booking is saved to the existing Supabase table and a confirmation
email is sent through Resend.

Context: read CLAUDE.md and the app's existing form and Supabase code first. The table is
probably `classes`; confirm its name and schema before writing any queries. The Resend key is
already in the env; do not print it.

Requirements:
- Class and time-slot selection, then a submit that saves the booking.
- A confirmation email to the visitor after the save succeeds.
- Mobile-first layout (most traffic is mobile).

Preferences: motion that makes the form feel premium. GSAP is a candidate, not a requirement.
Motion must not block input and must respect prefers-reduced-motion.

Open decisions (ask me): what the visitor sees if the slot is already full, and what they see
if the booking saves but the confirmation email fails.

Plan first: write a numbered plan with a checklist before editing.

Orchestration: plan with the strongest model and build in Claude Code. Then Codex runs an
independent review, Claude Code reviews that feedback, and confirmed issues get fixed.

Gates: do not deploy, commit or send real emails to anyone except a test address without asking.

Sanity checklist (show the evidence for each):
- A booking saves a row (show the row).
- The email arrives at the test address (show the Resend log).
- If the email fails after the save, the booking stays saved and the failure is logged (the
  visitor-facing message is an open decision above).
- The form works at 375px width (screenshot).

Quality pass: re-read the diff against the requirements and remove anything not listed.

Report back: files changed, checks with their results, what was not verified, open questions.
````

## Writing with missing facts

**Voice note**: "write a professional email to my colleague about a Garmin watch I found cheap for Black Friday"

**Bad**: stopping to ask "who's it to and what's the link?", or filling the gaps with an invented purpose ("so they can buy before it ends"), relationship ("we know each other") and a word limit.

**Good**: write the prompt at once and leave labelled placeholders for the gaps: `[COLLEAGUE NAME]`, `[PRICE]`, `[LINK]`, `[WHY I'M SENDING IT]`.

## Writing

**Voice note**

> rewrite this email to the venue guy, Tom, too long, I just want to say we're still on for the 12th, can he confirm the projector, and that I'll send the slides Friday. Keep it short, friendly, not salesy.

**Bad**: "Write a professional email to Tom confirming the event details, thanking him for his partnership and outlining next steps." It adds a thank-you and "partnership", loses the 12th, the projector and Friday, and gives no length.

**Good**

````text
Rewrite the email below to Tom (venue contact). Keep these three points, in this order:
1. We're still on for the 12th.
2. Can he confirm the projector?
3. I'll send the slides on Friday.

Short, friendly, not salesy. Follow my voice skill or the project's voice rules if there are any.
Add nothing beyond those points. Return the final email only.

Original email:
<paste>
````
