# QuickPlate Portfolio: Step-by-Step To-Do List

This file is the single source of truth for the to-do list. Earlier Word or other copies are superseded and should not be edited.

| Version | Date | What changed | Decision ID |
| --- | --- | --- | --- |
| 2.0 | 2026-12-05 | Adopted Update 1 and the living checklist | D-007 to D-010 |
| 2.1 | 2026-12-05 | Clarified Release 1 MVP and deferred scope | D-011 to D-012 |

## Actual time spent

Record actual hours for each step, including Step 3b, 11b and 20b. Re-estimate remaining work at the end of Sprint 0. Blank means not yet recorded.

| Step | Actual hours | Notes |
| --- | --- | --- |
| 1 |  |  |
| 2 |  |  |
| 3 |  |  |
| 3b |  |  |
| 4 |  |  |
| 5 |  |  |
| 6 |  |  |
| 7 |  |  |
| 8 |  |  |
| 9 |  |  |
| 10 |  |  |
| 11 |  |  |
| 11b |  |  |
| 12 |  |  |
| 13 |  |  |
| 14 |  |  |
| 15 |  |  |
| 16 |  |  |
| 17 |  |  |
| 18 |  |  |
| 19 |  |  |
| 20 |  |  |
| 20b |  |  |
| 21 |  |  |

## Update 1 working rules

- Run product and project management together. After every product step, check Jira, logs and status.
- Record ideas, classify and assess them; wait for Shoaib's decision before changes. See [Update 1](updates/update-01.md).
- Scope freeze applies during a phase; triage ideas at phase end. Set a v1.0 done date with Shoaib; later ideas go to v1.1.
- Earlier time estimates below predate Update 1 and must be re-estimated at the end of Sprint 0.


For Shoaib Shaikh | Prep for AI-heavy Junior PM and project coordination roles | December 2026
How to use this list
Work top to bottom. Every task is a checkbox. Don’t skip ahead. Each phase ends with a “Done when” list, so you know when to stop and move on. If a phase runs over its time, cut the optional steps instead of rushing the checks.
Take a 10 minute break after every block. Eat. Stop at a reasonable hour tonight so tomorrow is a full day.
Ground rules (read once, follow all weekend)
☐ Use only made-up data. Nothing from The UPS Store, Staples, Sopra Steria, or any real customer or card.
☐ Label every project as an independent project. Don’t present them as paid work or claim experience you don’t have.
☐ Whenever Claude writes something, check it before you keep it. Write down what you changed. This habit is what the job posting is asking for.
☐ Keep a running file called prompt-log.md. After each Claude session, paste the key prompts and note what worked, what Claude got wrong, and what you fixed.
☐ Save work to GitHub at the end of every block, not at the end of the day.
Part 0: Setup (30 minutes)
☐ Create or log in to your GitHub account.
☐ Create one public repo named ai-product-portfolio.
☐ Add a README.md with one line for now: “Independent projects showing how I use AI in product and delivery work.”
☐ Create these folders in the repo: 01-requirements-pack, 02-ticket-analyzer, 03-delivery-tracker, 04-meeting-notes-to-docs, 05-master-case-story, 06-project-coordination-pack, 07-ui-mockups, and a top-level file prompt-log.md.
☐ Open a new Claude chat just for this weekend, so context stays in one place.
☐ Start a notes file called questions-to-learn.md. Anything you don’t understand goes here, and you clear it at the end of each day.
The project in one paragraph
You are the product and project manager at QuickPlate, a made-up food delivery app (think Uber Eats). Late and wrong orders are driving support tickets and losing customers. You will run a 6-week project to fix it: a new Order Issue Resolution flow, where a customer reports a problem and gets a fast, fair resolution (refund, credit, or re-delivery), and customers and support can track issues, and restaurants can respond. Courier visibility and operations dashboard changes are deferred.
Every step below produces one document or artifact for your portfolio, and they all connect. A risk in your log shows up in your status report. A decision from a meeting shows up in your decision log. That is what makes it look like a real project.
Made-up team: you (PM), 5 developers, 1 QA, 1 designer, 1 support lead, 1 operations lead. Stakeholders: customers, restaurants, couriers, support, operations and finance, engineering, QA, design.
Where things go in your repo:
01-requirements-pack: Steps 4, 6, 11, 12
02-ticket-analyzer: Step 5
03-delivery-tracker: Steps 13 to 15 (Jira)
04-meeting-notes-to-docs: Step 16
05-master-case-story: Step 20b, the one-page story of the whole project (no coding)
06-project-coordination-pack: Steps 7 to 10, 17, 18
07-ui-mockups: Step 11b
Phase 1: Set up (about 30 minutes)
Step 1: Confirm your repo (5 minutes)
☐ Your repo exists with the folders from Part 0. Add one more folder: 06-project-coordination-pack.
☐ Create prompt-log.md and verify-checklist.md in the repo root. In verify-checklist.md write: recompute every number, click every link, mark anything Claude invented, check names and dates against your own source, and check the tone sounds like you.
Step 2: Write product-brief.md (20 minutes)
☐ Describe QuickPlate: what it is, the five main features (browse and order, live order tracking, payments, ratings, help and support), and the users (customer, restaurant, courier, support agent, operations). Make clear that QuickPlate is one app with a customer mode, a restaurant mode, and a courier mode, that support agents use internal tools, and that operations use built-in dashboards and reports.
☐ Add three known pain points: late orders with no updates, wrong or missing items, and slow refunds.
☐ Add the made-up team and the stakeholder list above. Then add two separate sections: How QuickPlate works today (present tense only) and What the project adds (the goal). Never describe a project goal as something that already exists.
Step 3: Write the problem paragraph and open your Jira account (10 minutes)
☐ Write 3 to 4 sentences: who is affected, what goes wrong, and what it costs (support load, lost customers).
☐ Create a free Jira Cloud account with a personal email, never an employer account. Check Atlassian’s current free plan limits.
☐ Confluence is optional but useful for the charter and decision log. Add it from the same account if available.
Done when: product-brief.md and the problem paragraph are in the repo, and Jira is ready to log into.
Step 3b: Project foundation and Jira initiation
☐ With Shoaib, develop charter v0.1: problem, goal, rough scope, out of scope, success measures to be confirmed, constraints and assumptions.
☐ Create stakeholders and a simple RACI for roles and decision rights.
☐ Create the combined Decision and Change Log, risk log and assumptions log, each with a first entry. The decision log is back-filled under Update 1.
☐ Create a one-page change control approach and Definitions of Ready and Done for stories.
☐ Set up a team-managed Scrum Jira project, key QP, after checking the plan. Its description must say: Simulated project. Team activity is simulated.
☐ Create three epics without stories: Report an issue, Resolve and refund, Visibility for restaurants and support. Courier visibility is deferred.
☐ Set columns To Do, In Progress, In Review, In Testing and Done; flag blocked work. Use design, build, testing, support-readiness, decision and change-request labels.
☐ Create release Order Issue Resolution v1.0 pilot. Keep risks and decisions in the logs, linked from Jira work by ID.
☐ Track discovery and initiation in Sprint 0 and move items as work progresses. Create Sprints 1–3 at their planning sessions, not in advance.

Phase 2: Discover (about 2 hours)
Step 4: Research similar apps (30 minutes)
☐ Ask Claude, with web search on, to find 3 food delivery apps and explain how each handles late or wrong orders. Ask for a link for every claim.
☐ Open every link yourself. Delete any claim you can’t find on the page.
☐ Write a half-page research note in 01-requirements-pack: what others do, what you would borrow, what you would avoid, and what you could not verify.
Step 5: Analyze support tickets (1 hour 15 minutes)
☐ Decide on 8 problem themes (for example: order arrived late, missing item, wrong item, cold food, refund taking too long, no ETA updates, courier could not find address, hard to reach support). Give each a rough share and save it as answer_key.csv. Don’t show it to Claude yet.
☐ Ask Claude to write 50 fake tickets at a time, four times. Fields: ticket_id, date (over 8 weeks), channel (app, email, phone note), customer segment, restaurant type, message. Ask for typos, angry tone, vague ones, some with two problems, and about 10 near-duplicates. Save as tickets.csv.
☐ Read 30 tickets yourself. Rewrite the ones that don’t sound real.
☐ In a new chat, give Claude the tickets (without the answer key), ask it to propose themes, then label all tickets in batches of 40. Save as labeled_tickets.csv.
☐ Compare to your answer key and calculate the match rate. Write down why mismatches happened. Put this in a short How accurate was it? section.
☐ Count tickets per theme, per week, and per segment. Write the top 3 problems with a recommended action and owner for each.
☐ Write a one-page findings memo to the product team and save everything in 02-ticket-analyzer.
Step 6: Problem statement, goals, and success measures (20 minutes)
☐ In 01-requirements-pack, write: the problem (2 to 3 sentences, using your findings), who is affected, goals, non-goals, and how you will measure success (for example: time to resolve an issue, tickets per 1,000 orders, repeat-complaint rate).
☐ Ask Claude: What’s unclear or missing here? Fix what is fair, ignore what isn’t.
Done when: you have a research note, the ticket analysis with accuracy numbers, a findings memo, and a problem statement.
Phase 3: Initiate and plan (about 2 hours)
Save everything in 06-project-coordination-pack.
Step 7: Finalize and baseline the charter
☐ Update charter v0.1 using discovery findings, finalize v1.0 with Shoaib and tag the repository baseline-v1.0.
☐ Review the charter as a skeptical executive; keep scope, assumptions and success measures traceable to evidence.
Step 8: Stakeholder and communication plan (25 minutes)
☐ List each stakeholder group, what they care about, how much influence they have, and what you need from them.
☐ Make a communication table: who, what information, how often, which channel (weekly status email, daily standup, sprint review, Slack).
Step 9: Task list and schedule (35 minutes)
☐ Break the 6 weeks into workstreams (design, build, testing, support and operations readiness, launch) and about 25 tasks with owners, durations, and dependencies.
☐ Mark 4 to 5 milestones (requirements signed off, build complete, testing complete, pilot start, full launch).
☐ Ask Claude to turn it into a simple Gantt chart (Mermaid or a spreadsheet). Check that dependencies make sense.
Step 10: Risk log (20 minutes)
☐ Write 8 to 10 risks: description, likelihood, impact, owner, response, and status. Examples: restaurant mode of the app can’t show new statuses, restaurant response readiness, refund policy interpretation, QA capacity.
☐ Ask Claude for 5 more risks you missed. Keep only the realistic ones.
Done when: charter, stakeholder and communication plan, schedule, and risk log are in 06-project-coordination-pack.
Phase 4: Define the solution (about 4 hours 30 minutes)
Save everything in 01-requirements-pack.
Step 11: Requirements pack (2 hours 30 minutes)
☐ Context and assumptions: half a page on how issue reporting works today and what is going wrong. Mark anything unsure as to confirm.
☐ Let Claude interview you: Before you write anything, ask me the 10 most important questions a product manager should answer first. Answer them in writing.
☐ Flow diagram: list the happy path (customer reports an issue, picks the problem, adds a photo, gets a resolution), then every point where it can fail. Ask Claude for a Mermaid diagram and check every arrow.
☐ User stories: 6 to 8 stories covering the Release 1 customer, restaurant, support agent, and operations data export, each with Given / When / Then acceptance criteria. Ask Claude which criteria are vague or untestable and tighten them.
☐ Edge cases: write 10 on your own first (duplicate reports, photo upload fails, order already refunded, restaurant disputes the claim, courier marked it delivered). Then ask Claude for more, grouped by timing, data, permissions, customer behavior, and third-party services. Keep 15 or more that are realistic.
☐ 15 test cases in a table: ID, scenario, steps, expected result.
☐ Release checklist: testing, documentation, support enablement, pilot plan, monitoring, rollback.
☐ Open questions: what you would ask engineering, QA, support, finance, and legal.
Step 11b: UI screens (1 hour 30 minutes)
Save everything in 07-ui-mockups.
☐ Pick 3 screens: (1) the customer reports a problem with an order (issue type, photo, submit), (2) the customer sees the resolution and its status, (3) the support agent or restaurant view of the issue.
☐ For each screen, write 3 to 5 lines on what it must show and do, and list the user stories and acceptance criteria it covers.
☐ Create the screens as simple wireframes or mockups. Claude can generate them, or use a free tool like Figma. Draw your own simple layouts and don’t copy any real app’s branding or screens.
☐ Check each screen against its stories. Write down any missing requirement the screen reveals and add it to your requirements pack.
☐ Add a short README that calls them concepts to communicate requirements, not finished design work.
Step 12: Developer-ready test (30 minutes)
☐ Open a brand new Claude chat, paste in the pack, and ask: You are a developer about to build this. What questions would you ask before starting? What’s ambiguous?
☐ Fix the gaps, then add an AI notes section: where you used Claude, what it got wrong or invented, and what you fixed.
Done when: the folder has the context, flow diagram, stories with criteria, 15+ edge cases, 15 test cases, release checklist, open questions, UI screens, and AI notes.
Phase 5: Simulated sprints
Save work in 03-delivery-tracker. Do not bulk-import fabricated issues. Create work as the project progresses.
☐ Before each sprint Shoaib writes stories and acceptance criteria and orders the backlog. Refine the top stories against the Definition of Ready. The simulated developers and QA ask clarifying questions, identify dependencies, estimate story points and propose a commitment; Shoaib decides.
☐ Compress each sprint into one working session. AI simulates plausible blockers, a test bug, an ambiguous-story question and a slipping story. Record simulated events and results in docs/simulation-log.md. Shoaib makes every decision, runs the review and retrospective, and updates Jira, logs and sprint notes.
☐ Product owner responsibilities: backlog order, stories, acceptance criteria, linking epics to goals and accepting or rejecting work. Project manager responsibilities: sprint goals, capacity, blockers, logs, changes, status, reviews and retrospectives.
Step 13: Sprint 1
☐ Plan and simulate Sprint 1, review results, update records and record actual time.
Step 14: Sprint 2, change request and reporting
☐ Plan and simulate Sprint 2, including the operations lead's courier delay reason request. Assess schedule, effort, risks and affected documents; Shoaib decides, then update Jira and the logs.
☐ Build filters, dashboard and an AI status report once Jira contains actual simulation data. Check every reported number against the export. Use status, epic and release progress, blocked items and created versus resolved; compressed sprint timing makes burndown unrealistic.
Step 15: Sprint 3 and release readiness
☐ Plan and simulate Sprint 3, review and retrospect. Check release readiness and record decisions and carryover.

Phase 6: Communicate (about 1 hour 30 minutes)
Step 16: Meeting notes to project documents
Save everything in 04-meeting-notes-to-docs.
☐ Use notes from the simulated sprint planning, reviews, retrospectives and change discussion as raw input; do not invent separate meetings.
☐ Write reusable prompts for summaries, action items, decisions, risks, stakeholder updates and release notes. Do not invent owners or dates; write owner missing if needed, preserve decisions and show reversals and date changes.
☐ Compare outputs against source notes, count errors and refine prompts. Record AI notes and update the prompt log.

Phase 7: Launch and close (about 1 hour 30 minutes)
Save everything in 06-project-coordination-pack.
Step 17: Launch documents (50 minutes)
☐ Release readiness checklist: testing done, documentation, support enablement, pilot plan (for example 10 percent of orders in one city for one week), monitoring and alerts, rollback plan, and sign-offs.
☐ Customer-facing release notes: short, plain, no jargon.
☐ A support enablement note: what changed, what agents should say, common questions, and who to escalate to.
Step 18: Closure report (40 minutes)
☐ Write a closure report: what was delivered vs planned (use numbers from your Jira dashboard), what went well, what didn’t, risks that happened, lessons learned, and next steps.
☐ Ask Claude to challenge your lessons learned: Which of these are generic and which are specific and useful?
Done when: the launch documents and closure report are in 06-project-coordination-pack.
Phase 8: Package (about 2 hours 45 minutes)
Step 19: Project READMEs (1 hour)
☐ In each folder, add a README with these headings: Problem, What I built, How I used Claude, What Claude got wrong, How I checked it, What I’d do next.
☐ Run verify-checklist.md on each folder.
Step 20: Main README with two views (30 minutes)
☐ Write the main README: who you are (2 lines), what QuickPlate is, a one-paragraph summary of each folder, and a line stating the projects are independent and use made-up data.
☐ Add two paths: Product roles (Steps 4 to 6, 11, 11b, 12, 16) and Project coordination roles (Steps 7 to 10, 13 to 18).
Step 20b: Master project case story (45 minutes)
Save it in 05-master-case-story.
☐ Write a one-page story of the whole project: the problem (with your numbers, such as the 7 to 10 business day refund wait), what you did in each phase, what you produced (link every folder), the results in the simulated project (from your Jira numbers and closure report, labeled as simulated), and what you learned.
☐ Ask Claude to critique it as a hiring manager who skims for 60 seconds. Cut anything generic.
☐ Link it at the top of your main README.
Step 21: Publish and share (30 minutes)
☐ Pin the repo on GitHub and add it to LinkedIn Featured, along with the Jira walkthrough recording.
☐ Write one resume line, for example: Ran a made-up food delivery project end to end (charter, requirements, Jira tracking, status reporting, closure) using Claude, with every AI output checked and documented.
☐ Write a 30-second story you can say in an interview: I use Claude to turn messy inputs into requirements, findings, trackers, and documents, I check everything, and here’s a time it got something wrong and how I caught it.
After the 21 steps
☐ Mock assessment (about 1.5 hours): record your screen, pick a new task (15 customer comments to summarize, a vague request to turn into stories, or a changelog to turn into release notes), work for 45 minutes while explaining out loud, then watch it back. Score yourself on context given, challenged Claude, checked facts, nothing confidential, clear next steps, and explained thinking.
☐ Coding is on hold until this portfolio is done. A separate coding project comes later.
Schedule at a glance
Tonight (about 4 to 5 hours)
☐ Phase 1: Set up
☐ Phase 2: Discover
☐ Phase 3: Initiate and plan (finish tomorrow morning if needed)
Tomorrow (about 10 hours)
☐ Morning: Phase 4, Define the solution
☐ Lunch break, a real one
☐ Afternoon: Phase 5, Run and track in Jira
☐ Evening: Phase 6, Communicate
Day three
☐ Phase 7: Launch and close
☐ Phase 8: Package
☐ Mock assessment
The previous 18 to 19 hour total predates Update 1 and is not a current estimate. Re-estimate after Sprint 0. If you fall behind, protect these in order: Phase 5 (Jira), Phase 4 (requirements), Phase 3 (planning documents), Phase 2 (tickets), Phase 6, then 7 and 8. Take a 10 minute break after every block and eat.
Before you apply
☐ The repo has honest READMEs for every folder, each showing how you used Claude and how you checked it.
☐ You have a Jira dashboard walkthrough recording and screenshots.
☐ You’ve done at least one recorded mock assessment and fixed what you saw.
☐ You can tell your 30-second story.
☐ You have two or three stories ready from ISOCEL and The UPS Store about reconciliation, release coordination, and handling conflicting priorities.
☐ For each job you apply to, you’ve added a short note on how your method applies to that company’s product. Your product can be swapped without changing the method.
