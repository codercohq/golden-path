# What people at Linkly told us

Before the project started, we spoke to people across Linkly about how building and shipping services works today. These are the notes.

They don't all agree. Part of your job is deciding what to do when they don't.

---

## Priya, backend developer, Links squad

> "I just want to write code and see it live. Every time I need something I raise a ticket and wait."

- Joined eight months ago. Her first change took three weeks to reach production
- Doesn't want to learn Kubernetes. "I'll do it if I have to, but that's not my job"
- Copies other people's YAML and hopes it works
- Wants to see if her service is healthy without asking someone

---

## Tom, senior developer, Analytics squad

> "Templates are fine until they don't fit. Don't lock me in."

- Writes Go, not Python. Every internal example he's seen is Python
- His worker has no web endpoint at all. It only reads from a queue
- Has strong opinions about how his service should be configured
- Happy to follow a standard if he can change it when he needs to

---

## Amara, head of security

> "Last year someone made a bucket public by accident. It took us four days to notice."

- Nobody should have admin. Not developers, not pipelines
- Wants every change to AWS reviewed and on record: who asked, who approved, what changed
- Worried about the shared access key the Integrations squad still uses
- "Fast is fine. Fast and unreviewed is not"

---

## Dan, head of finance

> "Our AWS bill went up 40% this year and nobody can tell me which team spent it."

- Wants to know what each squad costs
- Has found things running all weekend that nobody was using
- Doesn't mind spending money, minds wasting it
- Asks every quarter if anything can be switched off. Nobody knows

---

## Jas, engineer on call this month

> "At 3am I can't tell which service is broken, who owns it, or how it was deployed."

- Every service logs and reports health differently, or not at all
- Two services have no dashboard. Customers find the problems first
- Rolling back means finding whoever deployed it last
- Wants every service to look and behave the same when things go wrong

---

## Kemi, CTO

> "I'm not asking for a fancy portal. I'm asking for a developer to go from idea to live in half an hour, safely."

- Has funded the platform team for one quarter. After that, the squads need to be able to use it without you
- Wants to see it working, not slides about it
- Will judge it on whether developers actually use it
