# Linkly

Linkly makes short links for businesses. Customers create branded links, share them in campaigns, and see who clicked, where and when. About 2,000 business customers, 140 staff, 38 engineers.

Two years ago Linkly was one app on one server. Now it's six product squads, each shipping their own services, and the way new services get built hasn't kept up.

---

## The squads and what they run today

| Squad | What they own | Services today | How it runs today |
|---|---|---|---|
| **Links** | Creating and redirecting short links. The core product | `link-api` (Python), `redirector` (Go) | Containers, deployed by a pipeline someone copied two years ago |
| **Analytics** | Click stats and reports for customers | `click-worker` (Go), `reports-api` (Python) | Containers. The worker reads from a queue |
| **Accounts** | Sign-up, login, billing | `accounts-api` (Python) | One EC2 server, set up by hand. Nobody wants to touch it |
| **Growth** | Marketing pages and experiments | `campaigns` (Python) | Containers. Often waits weeks for new environments |
| **Integrations** | The public API for partners | `partner-api` (Python) | Containers. Uses a shared AWS access key from 2023 |
| **Mobile** | Backend for the mobile apps | `mobile-gateway` (Go) | Containers. No dashboard, so problems are found by customers |

Every squad does things slightly differently. Four different Dockerfile styles, three different pipeline setups, two services with no health check at all.

---

## How a new service gets built today

The last new service, `reports-api`, took **two weeks, six tickets and three teams** to go live. It still launched with no monitoring, and a customer found the first bug.

---

## The platform team

Until now: two engineers, both busy keeping the lights on. Most of their week goes on tickets from the squads.

Now: you. The CTO has funded a proper platform team for one quarter to fix this.

---

## What the CTO has asked for

> A developer asks for a new service and, within 30 minutes, it's live on HTTPS with a dashboard. Any AWS resources it needs come through a reviewed pull request. No tickets, no clicking in the console.

Everything else is for you to work out. Start with the people in [interviews.md](interviews.md).
