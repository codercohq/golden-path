# Golden Path: a self-service platform for developers

Turn "raise a ticket and wait two weeks" into "new service live in 30 minutes".

---

## The situation

You've joined the platform team at Linkly, a scale-up with six product squads. Every new service takes about two weeks of tickets and waiting between teams.

The CTO has set one goal for the quarter: **a developer asks for a new service and, within 30 minutes, it's live on HTTPS with a dashboard. Any AWS resources it needs come through a reviewed pull request. No tickets, no clicking in the console.**

You build that paved road.

To understand the problem, start with [linkly/company.md](linkly/company.md) and what people told us in [linkly/interviews.md](linkly/interviews.md).

---

## Your job

**You decide what to build.** In week 1, research the problem and write your own requirements: what your platform must do, what it won't do, and how you'll prove it works. Agree them with the product owner, then deliver them.

**We need to see your decisions.** Every significant choice you make must be written down in your repo, with the options you considered and why you chose what you did. How you record them is up to you.

The platform is the product. No app is handed over: write whatever services you need to prove it works.

---

## The rules

- 4 weeks, a team of 5, **$200 of AWS** per team
- AWS and Kubernetes
- Everything in code, deployed by a pipeline. Nothing built by hand in the console
- No long-lived AWS credentials
- Tear down between work sessions
- Working product on **Tuesday of week 4**, code freeze on **Sunday of week 4**

---

## What we mark

- **It works.** Live, a new service goes from request to HTTPS in 30 minutes or less, with nothing done by hand
- **It's safe.** A developer can't break other teams' services, run up the bill, or give themselves more access than they should have
- **You delivered what you committed to.** We mark against your own requirements
- **You can defend it.** You can explain any decision and any file we point at

---

## Showcase

On the platform rebuilt from frozen code, a team member creates a new service live and the room times it. Commits made by the live demo itself are exempt from the code freeze.

---

## Found a bug?

If you spot a real bug in anything CoderCo provided, open a PR with screenshots of the bug, your fix, and the same scenario working after the fix. Good fixes stand out at grading time.

Everything else is on you. Good luck.
