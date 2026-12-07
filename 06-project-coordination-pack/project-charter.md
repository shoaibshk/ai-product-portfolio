# QuickPlate Order Issue Resolution project charter

| Version | Date | What changed | Decision ID |
| --- | --- | --- | --- |
| 0.1 | 2026-12-06 | Initial charter compiled for initiation; targets and details to be confirmed through discovery. | D-008, D-011 to D-014 |

QuickPlate is a fictional product. This independent portfolio project simulates team activity and delivery; all data and outcomes are simulated. This is an initial charter, not an approved baseline.

## Problem

When an order is late, wrong, or missing items, QuickPlate customers have no simple way to report it, and the process that follows is slow and manual. Customers use a generic Help page with no issue type or photo upload, while support agents work from tickets that aren't linked to orders. Refunds require manual review and batch processing, with team lead approval for amounts over $50; the assumed typical wait is 7 to 10 business days. This can frustrate customers, add repeat contacts and support workload, and risk lost customers. The size of the problem will be explored using simulated discovery data.

## Goal and hypothesis

Within six weeks, launch a first version of an Order Issue Resolution flow. It lets customers report a late, wrong or missing order with details and evidence and gives support an issue record to help resolve cases faster and more consistently. Customers are kept informed and issue data improves visibility. Measurable targets and delivery feasibility are to be confirmed after discovery.

Hypothesis: structured reports and an agent record with suggested resolutions will reduce time to decision and repeat contacts and improve consistency.

## Release 1 scope

- Customers report an issue from the order screen, select an issue type, describe the problem, add a photo and see status and resolution. Photo requirements by issue type are to be confirmed.
- Support sees order details, the report, photos and timeline, with policy-based suggested options and a built-in approval request for refunds above $50.
- Restaurants see linked issues and respond with a simple note.
- Capture issue type, status and resolution time, and provide an export to operations.
- Run a limited pilot in one city. City, order share and duration are to be confirmed; 10 percent is an example, not an approved target.

Refund, credit, re-delivery and decline are possible resolution decisions; their detailed rules are to be confirmed.

## Out of scope

- Courier visibility into delivery issues and issue-level additions to operations dashboards; both are deferred.
- Changes to the refund policy, approval threshold, daily finance batching or card processing time.
- Hands-on software coding in this independent simulated project.

## Success measures

All targets are to be confirmed after discovery. Report the sample size and limitations with each measure.

- Usage: share of issues on pilot orders submitted through the new flow; also measure started reports submitted.
- Time to decision: median and 90th percentile elapsed business time from submission to decision recorded and communicated; compare pilot and non-pilot cases where data permits. Business hours, treatment of open cases and matching are to be confirmed. Finance batch and bank processing are outside the main measure.
- Repeat contacts: share of issues with a customer follow-up about the same issue after the initial report and before case closure, counting each issue once; compare groups where data permits.
- Proposed guardrails: disputes or reversals and post-resolution satisfaction, if available.

The generated ticket dataset supports theme analysis; its row count is not a representative volume estimate. A separate simulated model will estimate pilot and comparison volumes using stated assumptions. If evidence is insufficient, an extension is the default option subject to approval; otherwise report the outcome as inconclusive.

## Constraints and assumptions

- Six-week project and a fixed fictional team: Shoaib as PM and product owner, five developers including the engineering lead, one QA, one designer, one support lead and one operations lead.
- Existing policy, approval threshold, finance batches of 200 per day and card timing remain unchanged as assumption A-001.
- Simulated sprints are compressed; time-based Jira charts do not represent real elapsed delivery time. The project does not claim measured real-world results.

## Dependencies

- Support and operations prepare precise resolution rules, finance is consulted and the COO approves them before relevant requirements are baselined.
- Engineering confirms access to order details and timestamps; photo security, access and retention require a privacy/security recommendation, engineering feasibility check and COO approval.
- Support agents and participating restaurants are ready for the pilot. The response window and how support proceeds without a restaurant response remain open.

## Stakeholders and decision rights

The COO sponsors the project, approves the charter baseline, resolution rules, photo-retention policy and post-baseline scope or schedule changes, resolves escalations and decides the pilot outcome. Shoaib coordinates delivery, orders the backlog, defines stories and accepts or rejects work. See [stakeholder list and RACI](stakeholder-raci.md).

## Initial risks

- R-001: Agreement on policy rules may delay or cause rework in policy-dependent requirements.
- R-002: The pilot may produce too few eligible cases for a reliable decision.

See [risk register](quickplate-risk-register.xlsx) for assessments, owners, actions, triggers and contingencies. Critical-path effects and six-week feasibility remain to be established in the schedule.

## Open questions

- Set numerical targets, pilot assignment and comparison method, eligible case minimum and pilot dates after discovery.
- Decide photo requirements by issue type, failure handling and retention details.
- Agree restaurant response window and decision rules when a response is unavailable.
- Confirm simulated volume inputs and how open cases are handled when measuring results.

## AI notes

ChatGPT helped organize Shoaib's project goal, scope, dependencies, risk assessments and proposed measures into this initial charter.
