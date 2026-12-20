[Português](README.md) | [English](README.en.md)

<img src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:2563EB,50:4F46E5,100:7C3AED&text=TalentoFlow&fontSize=72&fontColor=ffffff&fontAlignY=38&desc=Smart%20recruiting%20with%20automation%20and%20AI%2C%20end%20to%20end&descSize=20&descAlignY=60" width="100%" alt="TalentoFlow, smart recruiting with automation and AI, end to end" />

<p align="center">
  <img src="https://img.shields.io/badge/Automation-with%20AI-7C3AED?style=for-the-badge" alt="Automation with AI" />
  <img src="https://img.shields.io/badge/Workflow-n8n-2563EB?style=for-the-badge" alt="Workflow in n8n" />
  <img src="https://img.shields.io/badge/Assessment-validated%20JSON-4F46E5?style=for-the-badge" alt="Assessment in validated JSON" />
  <img src="https://img.shields.io/badge/Demo-fictional%20data-0EA5E9?style=for-the-badge" alt="Demo with fictional data" />
</p>

**By Nathália Carvalho, software engineer and fullstack developer, automation and AI.**

👉 **Open and test the live system:** https://nathycarvalhodev.github.io/talentoflow/

> All the data in the demo is fictional. No real person, company or job opening appears in the system.

![TalentoFlow screen with job openings, resume submission, assessment and dashboard](print.png)

*Screen from the TalentoFlow demo, with fictional data: open positions, resume submission, screening assessment and the recruiter dashboard.*

---

## Table of contents

1. [The problem it solves](#1-the-problem-it-solves)
2. [What the system does](#2-what-the-system-does)
3. [Results and impact](#3-results-and-impact)
4. [The candidate journey](#4-the-candidate-journey)
5. [The recruiter journey](#5-the-recruiter-journey)
6. [The automation workflow step by step](#6-the-automation-workflow-step-by-step)
7. [The structured assessment](#7-the-structured-assessment)
8. [Deduplication: one person, one profile](#8-deduplication-one-person-one-profile)
9. [Cultural fit for HR](#9-cultural-fit-for-hr)
10. [Talent pool and reuse](#10-talent-pool-and-reuse)
11. [Architecture](#11-architecture)
12. [Technical decisions and lessons learned](#12-technical-decisions-and-lessons-learned)
13. [How to test it in two minutes](#13-how-to-test-it-in-two-minutes)
14. [About the author](#14-about-the-author)

---

## 1. The problem it solves

Anyone who recruits for high turnover roles knows the scene: the same person applies today for one opening, next month for another, and each time becomes a brand new record. The history is lost, screening starts from scratch and the inbox becomes the official database.

TalentoFlow was born to put an end to that. The central idea is simple and changes everything: **one single candidate, with multiple interactions**. The person has a master profile, with skills, availability, portfolio and complete history. Each new application goes into that same profile, and AI screening compares the profile with the opening and delivers an assessment ready for the human decision.

## 2. What the system does

- 📋 **Job opening created through a form**, with automatic normalization of the requirements
- 📝 **Resume submission through the website**, with skills, availability and portfolio summary
- 🛡️ **Layered deduplication**, so nobody becomes two records
- 🧠 **Screening with an AI agent**, comparing resume and opening
- ✅ **Structured assessment in validated JSON**, with score, strengths, gaps and verdict
- 📊 **Recruiter dashboard**, with ranking by compatibility and process funnel
- 📬 **Report by email**, readable, with no copy and paste
- 🤝 **Cultural fit in the assessment**, with a score per criterion so HR can decide with context
- 🌱 **Living talent pool**, with search and reuse when a new opening comes up
- 🧾 **Audit of every workflow run**, step by step

## 3. Results and impact

The gain from TalentoFlow is not in automating for the sake of automating. It is in taking repetitive work away from recruiters and giving back time for the part only people do well: talking, evaluating context and deciding.

- 🧠 **Screening that reads the resume and returns a structured assessment.** Instead of a pile of resumes to open one by one, each application arrives with a compatibility score, strengths, gaps and verdict, always in the same format. Comparing people no longer depends on memory and spreadsheets.
- 🤝 **Cultural fit so HR can decide with context.** Technical skills and culture appear separately, criterion by criterion, with a reading of each score. The interview starts already knowing what to validate, and no decision is made by a number alone.
- 🌱 **Talent pool reused, not forgotten.** A good person with no right opening at the moment is kept with a reason, desired area and history. When a new opening comes up, the workflow searches the pool before starting from scratch and invites matching people back, with no new registration.
- 🛡️ **Deduplication that keeps one profile per person.** Email, phone and name similarity prevent repeated records. Someone who applies again adds an interaction to their history, and the recruiter sees the whole journey in one place.
- 📬 **Assessment ready to use.** The report arrives by email and feeds the ranking and the dashboard funnel. No copying and pasting between inbox, spreadsheet and system.
- 🧾 **Every run is auditable.** If any step fails, the record shows where it stopped. Reliable automation is automation that can be checked.

AI screens, organizes and explains. The final decision stays human, which is where it belongs.

---

## 4. The candidate journey

1. The person sees the open positions, with area, work model and requested skills.
2. They choose the opening and submit their resume in a single submission: name, email, availability, skills and a summary with portfolio.
3. Screening runs right away and the person sees their own result: compatibility score, cultural fit, strengths and gaps. In the form, they also say how they like to work, and that feeds the culture evaluation.
4. If they already had a profile, the system recognizes it and adds the new interaction to the history, without asking for a new registration.
5. If the person is good and the current opening is not the right match, they do not get a dry no and disappear. The profile goes into the **talent pool** and is considered again at the next opening.

## 5. The recruiter journey

1. Opens the position through the opening form. The workflow normalizes the data and publishes it.
2. Receives the assessment for each application by email, already structured.
3. Follows the **ranking** by compatibility on the dashboard, without opening resume by resume.
4. Moves people through the **funnel**: new application, AI screening, assessment ready, interview.
5. Opens the detail of any profile and sees strengths, gaps, **cultural fit by criterion**, history and the full assessment.
6. Keeps in the talent pool anyone who matches the company and does not have an opening yet, with the reason recorded.
7. When opening a new position, receives the pool suggestions already sorted by technical skills and fit, and invites the person back with one click.
8. Decides. AI screens and organizes, the final decision stays human.

## 6. The automation workflow step by step

The heart of TalentoFlow is a workflow orchestrated in **n8n**, where each node has a single responsibility:

![Diagram of the TalentoFlow workflow: an open position and a resume go into AI screening, which generates the structured assessment and the cultural fit, and a good person with no opening stays in the talent pool for reuse](fluxo.png)

*Diagram of the TalentoFlow workflow, drawn to explain the path of an application. It is not a screenshot: the opening and the resume meet in AI screening, which returns the structured assessment and the cultural fit, and anyone who matches the company stays in the talent pool until the right opening comes up.*

| Step | Node | What happens |
|---|---|---|
| 1 | 📝 Website form | Opening or application comes in through the page |
| 2 | 🔗 Webhook | Receives the submission and confirms receipt |
| 3 | 🧹 Normalization in JavaScript | Cleans fields, standardizes skills, validates required fields |
| 4 | 🛡️ Deduplication | Looks for the person by email, phone and name similarity |
| 5 | 🧠 AI agent | Compares resume and opening and builds the evaluation |
| 6 | 🤝 Cultural fit | Evaluates the match with the team way of working, criterion by criterion |
| 7 | ✅ JSON validation | Checks the assessment format and tries again if it comes broken |
| 8 | 🗄️ Database | Saves profile, application, scores, fit and history |
| 9 | 📬 Assessment email | Sends the readable report to the recruiter |
| 10 | 📊 Dashboard | Ranking, fit and funnel updated right away |
| 11 | 🌱 Talent pool | A good person with no opening is kept, with reason and desired area |
| 12 | 🔎 Search and reuse | A new opening searches the pool, sorts by match and invites people back |

Between one step and the next there are validations and error handling. If the AI answers outside the format, the workflow does not save garbage to the database: it validates, tries again and records what happened in the audit.

### The full canvas, node by node

![TalentoFlow n8n flow canvas with 18 nodes in 5 blocks: entry, single profile, intelligence, delivery and record, and talent pool](canvas-n8n-en.svg)

*n8n flow canvas drawn for this page, faithful to the 18 workflow nodes: 2 webhooks, JavaScript code nodes, database queries, an IF decision, 2 AI agents with JSON validation, email, webhook response, audit and the talent pool circuit. On the system page, every canvas node is clickable and shows input, output and error handling.*

| No. | Node | n8n type | Input | Output |
|---|---|---|---|---|
| 1 | 🔗 **Application Webhook** | Webhook | Name, email, job, skills, culture answers and résumé summary. | Raw application payload, handed to the next node. |
| 2 | 🧹 **Normalize Application** | Code · JavaScript | Raw webhook payload. | Clean, standardized application in the format the rest of the flow expects. |
| 3 | 🔎 **Find Existing Profile** | Postgres · SQL | Normalized email, phone and name. | Found profile with full history, or a new person signal. |
| 4 | 🔀 **Profile Already Exists?** | IF | Profile lookup result. | Yes route to update, no route to create. |
| 5a | ♻️ **Update Single Profile** | Postgres · SQL | Existing profile plus new application data. | Updated single profile, ready for screening. |
| 5b | ✨ **Create New Profile** | Postgres · SQL | Normalized application from a new person. | Profile created with a unique id. |
| 6 | 💼 **Fetch Job** | Postgres · SQL | Chosen job id. | Job requirements that feed the AI agents. |
| 7 | 🧠 **AI Screening Agent** | AI Agent · LLM | Person profile, résumé summary and job requirements. | Structured technical assessment, ready for validation. |
| 8 | 🤝 **Cultural Fit Agent** | AI Agent · LLM | Person culture answers and job culture profile. | Cultural fit score with a short reading per criterion, so HR decides with context. |
| 9 | ✅ **Validate Report JSON** | Code · JavaScript | Technical assessment and cultural fit from the agents. | Validated structured report, always in the same format. |
| 10 | 🗄️ **Store Application and Report** | Postgres · SQL | Validated report and person profile. | Complete record feeding ranking, funnel and dashboard. |
| 11 | 🧾 **Write Audit Log** | Postgres · SQL | Events from every execution step. | Queryable audit trail for the whole application. |
| 12 | 📬 **Send Report by Email** | E-mail | Stored structured report. | Report email to HR, with a dashboard link. |
| 13 | ↩️ **Respond to Webhook** | Respond to Webhook | Final screening result. | Immediate response on the candidate screen. |
| 14 | 🌱 **Decide Talent Pool** | Code · JavaScript | Technical score, cultural fit and job context. | Decision to store or continue in the process, with reason. |
| 15 | 📣 **New Job Webhook** | Webhook | Published new job data. | New job event that triggers reuse. |
| 16 | 🔎 **Search the Talent Pool** | Code · JavaScript | New job requirements and stored profiles. | Ranked list of matching people, with scores. |
| 17 | 💌 **Invite Returning Talent** | Code · JavaScript | List of people matching the new job. | Invite sent and profile moved to report ready. |

#### How each block works

**1. Entry.** The webhook receives the application the instant it is sent and the JavaScript code node normalizes everything before any decision: standardized email, phone, skills and text. Dirty data never reaches the rest of the flow.

**2. Single profile.** The flow looks the person up in the database before creating any record, in layers: exact email, normalized phone and name similarity. The IF node splits the paths between updating the single profile or creating a new one, and the job fetch node loads the real requirements the agents will use.

**3. Intelligence.** Two AI agents with different questions. The screening agent compares résumé and job and builds score, strengths and gaps. The cultural fit agent scores collaboration, autonomy, continuous learning, clear communication, results focus and adaptability, criterion by criterion. The validation node checks both JSON outputs before storing: a broken format goes back for a new attempt and is logged, never stored as garbage.

**4. Delivery and record.** The validated report is stored linked to the single profile, the audit log records time, step and result of every execution, the readable report email reaches the recruiter and the webhook response confirms everything on the candidate screen.

**5. Talent pool.** The decision rule in code stores people with good cultural fit and skills outside the current job, with reason and desired area. When a new job opens, the second webhook wakes the pool search, ranks matches by technical plus cultural fit and invites the person back reusing the profile, with no new signup and no asking for the résumé again.

#### Error handling, never silent

- A missing required field is rejected at entry, with a clear response to the page.
- A database query failure stops the flow and logs it. It never creates a duplicate in a hurry.
- Off format AI output is never stored: validation, new attempt and audit entry.
- A failed email is retried, and the dashboard remains the official source.
- An empty pool returns a logged empty list, with no error for the job owner.

## 7. The structured assessment

Instead of loose text that is hard to compare, each screening generates an assessment in the same format every time:

```json
{
  "candidate": "Marina Duarte Silva",
  "opening": "Automation and AI Analyst",
  "compatibility_score": 100,
  "verdict": "Recommend for interview",
  "strengths": ["n8n", "Automation", "AI and LLMs", "JavaScript", "REST API"],
  "gaps": [],
  "cultural_fit": {
    "score": 85,
    "verdict": "High fit",
    "criteria": [
      { "criterion": "Collaboration", "score": 92, "reading": "Matches the team way of working" },
      { "criterion": "Autonomy", "score": 92, "reading": "Matches the team way of working" },
      { "criterion": "Continuous learning", "score": 92, "reading": "Matches the team way of working" },
      { "criterion": "Clear communication", "score": 78, "reading": "Brings this value, the team asks for less of it" },
      { "criterion": "Focus on results", "score": 92, "reading": "Matches the team way of working" },
      { "criterion": "Adaptability", "score": 65, "reading": "Neutral for this opening" }
    ]
  },
  "talent_pool": {
    "in_pool": false,
    "reason": null,
    "desired_area": null
  },
  "availability": "Immediate",
  "interactions_in_profile": 2,
  "next_action": "Schedule interview"
}
```

With the structured assessment, the dashboard can sort, filter and compare applications without manual effort. It is the difference between automation that only moves data and automation that delivers a decision.

## 8. Deduplication: one person, one profile

Deduplication works in layers, from the most certain to the most likely:

1. **Exact email.** If found, it is the same person.
2. **Normalized phone.** Digits only, with the country code standardized.
3. **Name similarity.** For the case of a new email with the same name and similar skills, with review before merging.

When the person already exists, the new application does not create a new record. It goes into the master profile, the interaction counter goes up and the recruiter sees the whole journey: previous openings, previous scores and skill growth.

## 9. Cultural fit for HR

Technical skill says whether the person knows how to do the job. Cultural fit helps HR see whether they match the way that team works. In TalentoFlow, the assessment brings both, separately, so nobody confuses one with the other.

The criteria evaluated are six:

| Criterion | What the assessment observes |
|---|---|
| 🤝 Collaboration | Works well with others, shares and helps the team move forward |
| 🧭 Autonomy | Runs their own work without needing constant pushing |
| 📚 Continuous learning | Likes to study, test and grow in the role |
| 💬 Clear communication | Explains, records and warns before it becomes a problem |
| 🎯 Focus on results | Prioritizes delivery and impact, not just completed tasks |
| 🌊 Adaptability | Handles changes in priority and new scenarios well |

Each criterion gets a score and a short reading, such as "matches the team way of working" or "the team asks for it, the person did not highlight it". The overall fit score appears in the ranking, in the profile detail and inside the structured assessment. This way, two people with similar technical skills can also be compared by their match with the culture, and the interview conversation starts with the right points to validate.

Important: cultural fit here is support for the human decision, never an automatic sentence. The recruiter sees the reason behind each score and decides with context.

## 10. Talent pool and reuse

Good recruiting does not throw good people away. When a person matches the company, but the right opening does not exist yet or has already been filled, the profile goes into the **talent pool** instead of getting lost in an inbox.

The pool workflow works like this:

1. **Entry into the pool.** It happens in two ways: HR keeps the person through the button on the assessment, or screening notices good cultural fit with technical skills outside the current opening and keeps them automatically, recording the reason and the desired area.
2. **Profile kept in full.** Skills, cultural fit, availability, interaction history and the reason for being in the pool stay together in the single profile. No parallel spreadsheet.
3. **Search at any time.** HR searches the pool by name, skill or area, and compares each person with the chosen opening. The list already comes sorted by the sum of technical skills and fit.
4. **A new opening triggers the search.** When publishing an opening through the opening form, the workflow scans the pool before any promotion, finds who matches and records the suggestions in the audit.
5. **Reuse with no new registration.** With one click, the person is invited back to the opening: the profile leaves the pool, enters the funnel with the assessment ready, the history gains an interaction and nobody fills out a form again.

In the demo, three fictional people are already in the pool waiting for the right opening. Open a new automation position at the end of the page and watch the workflow find who was already kept there.

## 11. Architecture

```text
Website (opening and application forms)
        |
        v
n8n webhook
        |
        v
Normalization and validation (JavaScript)
        |
        v
Profile deduplication
        |
        v
AI agent (compatibility and cultural fit)
        |
        v
Assessment JSON validation
        |
        +--> Database (profiles, openings, applications, audit)
        +--> Email with the report for the recruiter
        +--> Dashboard (ranking, fit, funnel and profile detail)
        +--> Talent pool (search and reuse in a new opening)
```

- **Front end:** React with TypeScript in the full version, compiled page in the public demo
- **Automation:** n8n orchestrating webhook, normalization, AI agent, database and email
- **AI:** agent with an LLM generating a structured assessment, with output validation
- **Database:** relational, with unique profiles, applications, scores and audit trail
- **Security:** credentials outside the code, personal data only in the database, public demo only with fictional data

## 12. Technical decisions and lessons learned

- **AI output always validated.** Language models sometimes answer outside the format. The workflow treats that as part of the design, not as a surprise.
- **Single profile from the start.** Fixing duplicates later costs much more than deduplicating at entry.
- **Structured assessment, not free text.** Structure allows ranking, filtering and comparison. Free text only allows reading.
- **Audit on every run.** When something fails, the right question is where it stopped. The record answers it.
- **Technical skills and culture separated.** Skill score and cultural fit score appear side by side, without mixing. HR sees the reason behind each one.
- **Talent pool from the design stage.** A good person with no opening is a company asset, not a discard. Reuse is part of the workflow, not a manual favor.
- **Final decision human.** Automation takes repetitive work out of the way and leaves the decision with the recruiter.

## 13. How to test it in two minutes

1. Open https://nathycarvalhodev.github.io/talentoflow/
2. Click **Fill with example** on the resume submission and send it. Notice that the profile already existed and was reused, without duplication.
3. See the assessment with technical score, **cultural fit by criterion**, strengths, gaps and the saved JSON.
4. Scroll down to the dashboard and find the person in the ranking, with technical skills and fit side by side, and in the funnel.
5. Visit the **talent pool**, search by a skill, such as n8n, and see who is already kept there waiting for an opening.
6. Open a new position through the form at the end of the page, for example Automation Analyst with n8n and JavaScript, and watch the workflow suggest who was already in the pool.
7. Invite a person from the pool to the opening and notice: they return to the funnel with no new registration, with history preserved.

## 14. About the author

I am **Nathália Carvalho**, a fullstack developer focused on automation and AI. I build complete systems, from the database to the screen, and automation workflows that run in production. I have led a junior automation and AI team and delivered management, education and operations systems used in the daily life of companies.

- 🌐 Portfolio: https://nathycarvalhodev.github.io/
- 💻 GitHub: https://github.com/nathycarvalhodev
- 💼 LinkedIn: https://www.linkedin.com/in/nathalia-carvalho-de-albuquerque/

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&color=0:7C3AED,50:4F46E5,100:2563EB&section=footer" width="100%" alt="" />
