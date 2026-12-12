# Postman — Interview Prep (Round-Wise)

**Target role**: **Senior Engineer, IAM (Identity & Access Management)** @ Postman — listed for Hyderabad, Telangana, India ([LinkedIn JD](https://www.linkedin.com/jobs/view/4492905446/)). [Postman](https://www.postman.com/) is an API platform company (building, testing, documenting, and collaborating on APIs), so expect API design, developer-experience, and distributed-systems topics throughout — and, because the team is IAM, a strong lean toward authentication, authorization, and security-sensitive design.

**Role signal (from the JD)** — a **backend / distributed-systems** role, not frontend:
- **Team owns**: authentication, session management, access control, service accounts, invites — the identity layer that sits on the path of every authenticated request, so reliability and security matter most.
- **Seniority**: 5+ years building complex backend/distributed systems at scale; own projects end to end (requirements → design → rollout → production support); **lead execution for 2–3 engineers** (task breakdown, guidance, code reviews).
- **Valued tech**: Node.js, Java, Python, Go or Ruby; distributed systems and cloud; microservices at scale; databases, caching, queues, event-driven systems; testing, monitoring, incident response.
- **Plus, not required**: authentication, authorization, identity, RBAC, access control, security-sensitive systems.
- **Behavioral signals**: comfortable with ambiguity, makes and explains trade-offs, respectfully challenges PMs/EMs/peers, cares about observability and operational excellence, strong written and verbal communication.
- **Work mode**: Bangalore-based roles are in office 3 days a week, moving to 5 days by year-end. Confirm the Hyderabad arrangement with the recruiter.

**Confirmed so far**: the **Recruiter connect is done**, and the **Hiring Manager round is scheduled for Thu, 10-12-2026, 9:00–10:00 AM IST** with **Kratika Agrawal**. Everything else below (the other rounds, their order and content) comes from **third-party candidate write-ups, not from Postman** — treat it as a likely shape and confirm with the recruiter.

---

## 🏁 Interview Outcome

_Not yet happened — fill in after each round._

---

## 📊 Progress Tracking

Track your overall progress: `1/37 items completed`

| Section | Progress |
|---------|----------|
| Round 1 — Recruiter Screen | `0/3` |
| Round 2 — Coding / Machine Coding | `0/6` |
| Round 3 — System Design | `0/8` |
| Round 4 — Hiring Manager (scheduled) | `1/11` |
| Round 5 — Bar-Raiser / Culture Fit | `0/4` |
| Postman Domain Knowledge | `0/5` |

---

## Process Overview

**Likely shape** (per third-party write-ups, unverified): 5–6 rounds over roughly 3–4 weeks.

| # | Round | Length | Focus | Status |
|---|-------|--------|-------|--------|
| 1 | Recruiter screen | 30–45 min | Background, motivation, basic fit, logistics | **Done** |
| 2 | Coding / machine coding | ~60 min | Practical implementation, clean code, design patterns over classic DSA puzzles | Unknown |
| 3 | System design | ~60 min | API-first design, scalability, observability, developer experience | Unknown |
| 4 | **Hiring Manager** | ~60 min | Past projects, technical decisions, behavioral, values | **Scheduled** — Thu 10-12-2026, 9:00–10:00 AM IST, Kratika Agrawal |
| 5 | Bar-raiser / culture fit (optional) | ~45–60 min | Ownership, critical thinking, culture alignment | Unknown |

**Questions to confirm with the recruiter**:
- Which rounds remain after the HM round, and in what order.
- Whether the coding round is machine coding in your own IDE or a shared editor, and which languages are allowed.
- Work location and in-office days for the Hyderabad role.

---

## Round 1 — Recruiter Screen

**What it tests**: communication, motivation, and basic fit. Low technical depth, but a weak or rambling pitch sets the tone for later rounds.

* [ ] **2-minute pitch**: current role, one headline achievement with a number, and why Postman. Rehearse it out loud and time it.
* [ ] **Logistics answers**: notice period, location/work-mode preference, and compensation expectations. Decide beforehand what to share and when.
* [ ] **Questions for the recruiter**: process and timeline, team and role scope, and what a strong candidate looks like.

---

## Round 2 — Coding / Machine Coding

**What it tests**: working, readable code for a realistic problem, not a classic algorithm puzzle. Reported prompts are rate limiter, URL shortener, API-gateway-like components, and a file/directory manager. Treat these as examples of the family, not a confirmed question list.

**How to run it**: clarify requirements and scope first, sketch the classes/interfaces, get a working version, then discuss extensions. Narrate trade-offs throughout.

* [ ] **Environment ready**: IDE, runtime, and any libraries installed and smoke-tested before the call. Confirm whether you can use your own setup.
* [ ] **Re-solve 3 machine-coding prompts cold, with a timer** (~60 min each): Rate Limiter, URL Shortener, in-memory file system / directory manager. Practice bank: [`low-level-design`](https://github.com/ShubhamChouksey123/low-level-design) repo — link solutions here as `**Solved**:` notes when done.
* [ ] **Design-pattern fluency**: Strategy (rate-limit algorithms), Factory, Observer, Decorator, and Builder. Name a pattern only when it fits, and justify it.
* [ ] **Rate-limiter algorithms**: token bucket, leaky bucket, fixed window, sliding-window log, and sliding-window counter, with the trade-off of each.
* [ ] **Concurrency basics in your language** (Java): thread-safe collections, `ConcurrentHashMap`, atomics, locks, and how to make the rate limiter safe under concurrent access.
* [ ] **Extension and testing readiness**: after the first pass, be ready for "add feature X", "make it thread-safe", "make it distributed", and "how would you test this". Write a few quick assertions as you go.

**DSA backstop**: if a plain algorithm question appears, use the pattern notes in [`notes/`](../../../notes/) and the tracker in [`docs/questions-list.md`](../../questions-list.md). Hashing, heaps, sliding window, graphs, and trees are the most likely.

---

## Round 3 — System Design

**What it tests**: API-centric architecture, trade-off reasoning, and developer experience, in a company whose product is APIs. Reported topics are API gateway, URL shortener, social/news feed with async flows, and microservices.

**Structure to follow**: requirements (functional and non-functional) → scale estimates → API design → data model → high-level architecture → deep dive on one or two components → bottlenecks, failure modes, observability → trade-offs.

* [ ] **API design fundamentals**: REST resource modelling, idempotency, pagination, versioning, error format, rate limiting headers, and authentication/authorization (API keys, OAuth 2.0, JWT).
* [ ] **Design an API gateway end to end**: routing, auth, rate limiting, request/response transformation, circuit breaking, caching, and observability.
* [ ] **Design a URL shortener and a notification/feed system at scale**: ID generation, storage choice, caching, read-heavy vs write-heavy paths, and async fan-out.
* [ ] **Async and messaging**: queues vs streams, at-least-once delivery, retries with backoff, dead-letter queues, and idempotent consumers.
* [ ] **Data and consistency**: SQL vs NoSQL choice, sharding and replication, caching strategies (cache-aside, write-through), and consistency trade-offs (CAP).
* [ ] **Observability and reliability**: metrics, logs, traces, SLIs/SLOs, alerting, graceful degradation, and rollout safety. Draw on your own production experience.
* [ ] **IAM-flavoured design**: practise designing an authentication and authorization service — login and session/token lifecycle, refresh and revocation, SSO (SAML/OIDC), RBAC and permission checks at scale, multi-tenant isolation, audit logs, and abuse protection (rate limits, lockout, MFA).
* [ ] **Developer experience angle**: for every design, say how an API consumer would experience it (docs, SDKs, error clarity, sandbox, backward compatibility). Practice bank: [`system-design`](https://github.com/ShubhamChouksey123/system-design) repo.

---

## Round 4 — Hiring Manager (scheduled)

**Interview scheduled**: **Thursday, 10-12-2026, 9:00–10:00 AM IST** (60 min) — **HM Interview with Kratika Agrawal**, per the invite email from Postman.

**What it tests** (general pattern, not confirmed by the invite): depth and ownership in past work, technical decision-making and trade-offs, collaboration and conflict, motivation, and team/role fit. Expect little or no live coding. Confirm this with the recruiter.

* [x] **Confirm logistics**: date/time and interviewer are confirmed from the invite (see above). Still check the invite for the video link and join it a few minutes early.
* [ ] **Research Postman and the IAM team**: products (API Platform, collections, Flows, API Network), how Postman handles sign-in, SSO, teams/workspaces and roles, recent launches, and what the IAM team likely owns. Write 3–4 informed questions to ask.
* [ ] **Map your experience to IAM**: list where you have touched authentication, authorization, tokens/sessions, SSO, multi-tenancy, audit logging, or other security-sensitive code. Be honest about gaps and say how you'd close them. If you have little direct IAM work, lead with adjacent depth (API design, reliability, data consistency).
* [ ] **Prepare a technical-leadership story**: a project where you led 2–3 engineers — how you broke down tasks, gave technical guidance, ran code reviews, and handled someone who was blocked or behind. The JD names this explicitly.
* [ ] **Prepare an ownership and production story**: a project you took from ambiguous idea to production (requirements, design, rollout, on-call), plus an incident you debugged to root cause and the long-term fix. Reliability and operational excellence are central for an identity service.
* [ ] **Prepare a 2-minute "tell me about yourself"**: reuse the Round 1 pitch, tightened to the role.
* [ ] **Pick 3–4 deep-dive projects** and rehearse each in STAR form: context, your specific ownership, the key technical decision and its trade-offs, and a measurable outcome. Be ready for two or three levels of technical follow-up.
* [ ] **Prepare behavioral stories**: disagreement with a peer or manager, a production incident you owned, a missed or changed deadline, mentoring or influencing without authority, and feedback you acted on.
* [ ] **Prepare the "why leaving / why Postman" answer**: positive and forward-looking, without criticizing the current employer.
* [ ] **Prepare compensation and logistics answers**: expectations, notice period, and location/work-mode preferences.
* [ ] **Communication practice**: rehearse out loud using the six-beat structure in [`practice/narration-script.md`](../../../practice/narration-script.md). Communication is the consistently weakest axis across logged mock interviews ([`practice/README.md`](../../../practice/README.md)).

---

## Round 5 — Bar-Raiser / Culture Fit

**What it tests** (optional round, per third-party write-ups): critical thinking, ownership, curiosity, collaboration, and alignment with Postman's values. Run by a senior engineer outside the hiring team.

* [ ] **Read Postman's published values and culture material** and map two real stories to each theme (ownership, curiosity, collaboration, user focus). Don't recite the values back.
* [ ] **Prepare "tell me about a failure / mistake"** with what you changed afterward.
* [ ] **Prepare ambiguity and judgment stories**: a time you made a call with incomplete information, pushed back on a requirement, or simplified a design.
* [ ] **Prepare a few hard questions to ask**: how decisions get made, how the team handles incidents and technical debt, and what the first 90 days look like.

---

## Postman Domain Knowledge

Useful across every round, because the product is the domain.

* [ ] **Use Postman hands-on for an hour**: send requests, build a collection with environments and variables, write a pre-request script and a test, and run the collection in the runner.
* [ ] **Understand the product surface**: collections, workspaces, API definitions (OpenAPI), mock servers, monitors, Flows, and the public API network.
* [ ] **IAM fundamentals**: authentication vs authorization; OAuth 2.0 flows (authorization code with PKCE, client credentials), OIDC, SAML, JWT vs opaque tokens, session management, SCIM provisioning, RBAC vs ABAC, MFA, password storage, and common attacks (CSRF, token theft, privilege escalation).
* [ ] **Refresh API fundamentals**: HTTP methods and status codes, REST vs GraphQL vs gRPC, OpenAPI/Swagger, webhooks, and authentication schemes.
* [ ] **Skim recent Postman engineering/product news** (blog, changelog) for one or two talking points to mention naturally.

---

## References

- Invite email from Postman for the Hiring Manager round, received 09-12-2026 (primary source).
- [Postman](https://www.postman.com/)
- [Job description — Senior Engineer, IAM (LinkedIn)](https://www.linkedin.com/jobs/view/4492905446/)
- Third-party process write-ups used for the round outline (unverified, not from Postman):
  - [techprep.app — Postman interview process](https://www.techprep.app/blog/postman-interview-process)
  - [designgurus.io — Postman interview process, round by round](https://www.designgurus.io/answers/detail/what-is-the-postman-interview-process-like-round-by-round)
  - [jointaro.com — Postman software engineer experiences](https://www.jointaro.com/interviews/companies/postman/experiences/role/software-engineer/)
  - https://leetcode.com/discuss/post/5527905/postman-sde-fullstack-interview-experien-vujj/
