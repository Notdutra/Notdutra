## Hi, I’m Arthur Dutra

I’m a full-stack developer based in Alberta, Canada, and the founder of [Barley](https://usebarley.app/). I’m **open to full-stack roles**. Previously, I built product search and filtering APIs at Panvel and worked on automation tools at Dell Technologies.

[Portfolio](https://www.notdutra.dev/) · [Résumé (PDF)](https://www.notdutra.dev/Arthur-Dutra-Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/arthursdutra/) · [Email](mailto:notdutra@gmail.com)

### Building Barley behind the bar

Our recipe book was a PDF on an iPad. Searching for a lime margarita meant wading through every mention of lime juice and lime wedges. I built a search that lets me look up a drink by name, switch to ingredients and accept a suggested word with the space bar.

I’m the only developer behind [Barley](https://usebarley.app/). For several months, my coworkers and I used it to find recipes, count stock, handle tip-outs and get through our opening lists. I built it with TypeScript, React, Next.js and PostgreSQL on Supabase, with Stripe for subscriptions.

The demo recreates a scheduling bug I fixed. A coworker could agree to cover Friday, pick up an overlapping shift and still get approved for both. I added a second availability check in the same PostgreSQL transaction that reassigns the shift.

[Read the case study](https://www.notdutra.dev/barley/) · [Try the shift swap](https://www.notdutra.dev/barley/#shift-swap) · [Try the tip-out calculator](https://usebarley.app/features/tip-outs)

### More work

- [List Diff](https://listdiff.notdutra.dev/) compares pasted lists and flags missing entries, moved rows and likely typos.
- [Pomodori](https://pomodori.notdutra.dev/) is a focus timer with adjustable work sessions, breaks and alerts. [Source](https://github.com/Notdutra/Pomodori)
- [Portfolio source](https://github.com/Notdutra/Personal-Website) includes the [shift swap demo](https://github.com/Notdutra/Personal-Website/blob/main/src/app/barley/ShiftSwap.tsx) and my Next.js site.
