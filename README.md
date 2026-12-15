<p align="center"><img src="media/logo.svg" width="64" alt="GetHired logo"></p>

<h1 align="center">GetHired</h1>
<p align="center"><b>An AI job hunter for Germany.</b> It finds real, current roles, scores each one honestly against your CV and writes a tailored CV for the ones worth your time.</p>
<p align="center"><a href="https://gethiredapp.de"><b>gethiredapp.de</b></a> · free · made in Berlin</p>

<p align="center"><img src="media/demo.gif" width="360" alt="GetHired in 20 seconds"></p>

> This repository is a product showcase: what GetHired does, how it works and the decisions behind it. The source code is private.

---

## The problem

Looking for a job in Germany is a full-time job of its own:

- The same role sits on five job boards, half of them long filled or reposted.
- "Fluent German required" is often buried at the bottom of an English ad.
- Every application wants a CV in the ad's own words, and writing one takes an hour.
- After applying, nobody tracks who replied, who didn't, and when to follow up.

## What GetHired does

| | |
|---|---|
| 🔎 **Hunts** | Checks company career pages and public job boards across Germany every few hours. 7,000+ roles and 400+ employers so far. |
| 🎯 **Scores** | Rates every role from 0 to 100 against your CV, with the reasons it fits, the gaps, the German level the ad asks for and the seniority match. |
| 🕒 **Filters the noise** | Flags reposted and long-open ads, checks that links still work and hides roles that are closed. |
| 📄 **Tailors** | One tap writes a CV in the ad's wording, only from your real experience, as a clean PDF, plus ready answers for the application form. |
| ✅ **Checks** | An ATS keyword check shows which of the ad's keywords your CV covers, word for word. Every number in a CV is checked against your profile. |
| 📬 **Follows through** | Tracks each application from Applied to Offer, writes a polite follow-up after 7 days of silence and sends a short weekly email. |
| 🎤 **Prepares** | Interview prep with likely questions and model answers, practice with feedback, a review after each round and, after a rejection, a development plan. |
| ✋ **Stays honest** | Nothing is ever sent without you. You review, you apply. |

<p align="center">
  <img src="media/hunt.jpg" width="260" alt="Hunting roles across Germany">
  <img src="media/scores.jpg" width="260" alt="Roles ranked against your CV">
  <img src="media/tailored-cv.jpg" width="260" alt="A CV written for one role">
</p>
<p align="center"><sub>Screens use made-up example data.</sub></p>

## How it works

```mermaid
flowchart LR
  subgraph FIND[1. Find]
    direction TB
    A[Company career systems<br>Greenhouse, Lever, Ashby,<br>SmartRecruiters, Personio,<br>Workable, Recruitee, Workday] --> H
    B[Public job boards<br>Bundesagentur für Arbeit,<br>Arbeitnow] --> H
    H[Hunter<br>scheduled cloud jobs] --> D[(Database<br>Frankfurt, EU)]
    D --> S[Scoring 0 to 100<br>fast AI model]
  end
  subgraph APPLY[2. Apply]
    direction TB
    S --> C[Tailored CV and form answers<br>stronger AI model]
    C --> K[ATS keyword check]
    K --> P[PDF built in the browser]
    P --> U[You apply yourself]
  end
  subgraph TRACK[3. Track and prepare]
    direction TB
    U --> T[Pipeline<br>Applied, Interview, Offer, Rejected]
    T --> F[Follow-up email<br>after 7 days of silence]
    T --> I[Interview prep<br>likely questions, model answers,<br>practice with feedback]
    I --> N[Interview notes<br>review after each round]
  end
  subgraph GROW[4. Learn and grow]
    direction TB
    N --> O{Outcome}
    O -->|Offer| W[🎉 Done]
    O -->|Rejected| V[Development plan<br>with a training programme]
    V --> R[Career roadmap<br>and LinkedIn post ideas]
    T -.->|every decision| L[Weekly learning:<br>new scoring rules you approve]
    L -.-> S
  end
  D --> E[Weekly email<br>best new roles and follow-ups]
```

1. **Hunt.** Scheduled jobs pull roles straight from the hiring systems companies use, plus public boards. Going to the source means fewer expired and duplicate ads. A duplicate check by title and company spots reposts.
2. **Grow the company list by field.** When someone signs up, AI suggests about 30 employers that hire for their field near their city. Each one is then checked against the real career systems, and only companies with live jobs are added. A medical affairs specialist in Cologne and an RF engineer in Munich each get their own employers.
3. **Score.** A fast model scores each new role for each person against their profile and their own rules (German level, seniority, roles to skip).
4. **Learn.** Every Save, Applied and Not interested is a lesson. Once a week GetHired proposes a scoring rule from the decisions it got wrong, tests it on past decisions and waits for the person to approve it.
5. **Write.** A stronger model writes the tailored CV and form answers. The PDF is built in the browser, so no document leaves the device to be rendered.
6. **Check.** An ATS keyword check lists the ad's keywords and shows, word for word, which ones the CV covers and which ones the person has but words differently.
7. **Track.** After applying, each role moves through Applied, Interview, Offer or Rejected. After 7 days without a reply, GetHired drafts a short, polite follow-up email.
8. **Prepare.** Interview prep lists the questions this role is likely to ask, with model answers built from the person's real background, and gives feedback on practice answers, typed or spoken.
9. **Review and grow.** Interview notes are reviewed after each round for weak points. After a rejection, GetHired builds a development plan with a training programme. Across all roles, the career roadmap groups the most common gaps into a plan, and LinkedIn post ideas help recruiters for those roles find the person.

## Product decisions

- **Honest over flattering.** Scores are often low, on purpose. A 45 that says why is more useful than an inflated 80.
- **Human in the loop.** GetHired prepares, the person submits. No auto-apply, no spam to recruiters.
- **Facts only.** CVs use only what is in the person's profile. Numbers that are not in the profile are flagged before sending.
- **Privacy by design.** Data is stored in Frankfurt (EU). Every person can only ever read their own rows (row-level security). Sign-in is by email link, with no passwords to leak.
- **Cost guardrails.** A monthly AI budget is enforced in code, with per-person weekly limits for each feature, so a free product stays free.
- **Ship, listen, fix.** Launched on LinkedIn, then improved the same day from early users' feedback: roles without ad text, a list that went blank on one odd result, and employers missing outside product roles.

## Built with

- **Supabase:** Postgres database, row-level security, email sign-in, Edge Functions and scheduled jobs (pg_cron)
- **Vercel:** hosting for the web app
- **Large language models via API:** a fast model for scoring and a stronger one for writing
- **Resend:** sign-in and weekly emails
- **Plain HTML, CSS and JavaScript:** no framework, fast on any phone

## About

GetHired is a side project by **Sameh Basaly**, product manager in Berlin, built to explore what an AI-native job search can look like when it is honest by default.

[LinkedIn](https://www.linkedin.com/in/samehbasaly) · [Try GetHired](https://gethiredapp.de)

---

<sub>© 2026 Sameh Basaly. All rights reserved. Screens and video use made-up example data.</sub>
