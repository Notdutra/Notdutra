## Hi, I’m Arthur Dutra

I’m a full-stack developer based in Alberta, Canada, and the founder of [Barley](https://usebarley.app/). I’m **open to full-stack roles**. Previously, I built product search and filtering APIs at Panvel and worked on automation tools at Dell Technologies.

[Portfolio](https://www.notdutra.dev/) · [Résumé (PDF)](https://www.notdutra.dev/Arthur-Dutra-Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/arthursdutra/) · [Email](mailto:notdutra@gmail.com)

### Building Barley while bartending

At the restaurant where I work, servers used to read numbers off a receipt while a manager typed them into a computer. I built a guided tip-out that lets each server enter those numbers on their phone. For several months, my coworkers used Barley to handle tip-outs and keep track of recurring jobs like cleaning the grills.

I’m the only developer on [Barley](https://usebarley.app/). I use TypeScript, React, Next.js and PostgreSQL on Supabase, with Stripe for subscriptions.

One bug I missed at first was the time between a coworker agreeing to cover a shift and a manager approving it. Someone could pick up another shift in between. I added a second availability check in the same database transaction that reassigns the shift.

[Read the case study](https://www.notdutra.dev/barley/) · [Try the shift swap](https://www.notdutra.dev/barley/#shift-swap) · [Try the tip-out calculator](https://usebarley.app/features/tip-outs)

### More work

- [List Diff](https://listdiff.notdutra.dev/) compares pasted lists and flags missing entries, moved rows and likely typos.
- [Pomodori](https://pomodori.notdutra.dev/) is a focus timer with adjustable work sessions, breaks and alerts. [Source](https://github.com/Notdutra/Pomodori)
- [Portfolio source](https://github.com/Notdutra/Personal-Website) includes the [shift swap demo](https://github.com/Notdutra/Personal-Website/blob/main/src/app/barley/ShiftSwap.tsx) and my Next.js site.
