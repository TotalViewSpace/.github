# TotalView GitHub issue standard

Adopted 13 Dec 2026 for all TotalView projects (org TotalViewSpace). Status on 13 Dec 2026: organization level implemented (14 issue types, 9 issue fields, generic forms in `TotalViewSpace/.github`). Repository and project levels are applied project by project; existing projects (hs-p11 / #9, MyView #8, BakerNunn #5) are not migrated yet. Further org-level changes need the org owner's agreement.

Rule for placing anything: does it belong to the issue wherever it goes (organization), to the codebase (repository), or to the contract or plan (project)?

## 1. Organization level

### Issue types (14, org limit 25)

| Group | Types |
|---|---|
| Engineering | Requirement, Verification, Validation, Bug, Feature, Task |
| Management | Work Package, Deliverable, Milestone, Risk, Action, Meeting |
| Quality / ESA | RID, NCR/RFD/RFW |

- Types replace `type: X` labels.
- The former types "1. Requirement", "2. Verification (Design)", "3. Validation (Test)" (used by Axis 3) were renamed to Requirement, Verification, Validation on 13 Dec 2026. Project views filtering on the old names must be updated by hand.

Not types (mapped instead):

| Item | Becomes |
|---|---|
| SOW item | Requirement, Req level = SOW |
| SRD item | Requirement, Req level = SRD (User/System/HW/SW the same way; trace via sub-issues) |
| WBS group | Work Package with sub-issues; WBS code shows the level |
| Review gate (PCR, KCP#n, PAR, IOCR, Closure...) | GitHub built-in Milestone (replaces `in:` labels and any Review project field) |
| Document delivery | Milestone type, sub-issue of its Deliverable; Milestone kind = Document delivery; GitHub Milestone = the review it feeds |

Milestone, two separate jobs:
- GitHub built-in Milestone = review gate: groups issues due for it, progress bar. Per repo, one per issue; in a shared repo prefix the project ("P11 KCP#1").
- Milestone issue type = events needing their own record: contract/payment milestones, measurable events, penalised deadlines, document deliveries. Carries fields, dependencies (blocked by), approval.
- A Deliverable going to several reviews has one dated sub-issue per review, each with its own GitHub Milestone.

### Issue fields (org level, travel with the issue)

| Field | Values |
|---|---|
| Priority | Urgent / High / Medium / Low |
| Effort | High / Medium / Low |
| Start date, Target date | date |
| Req ID | text |
| Req level | SOW / SRD / User / System / HW / SW |
| Req class | Functional / Non-functional / Technical |
| Verification method | T / A / R / I |
| Compliance | C / PC / NC / NA |

Projects do not define their own Priority, Start/Finish date, Req ID or Level fields.

Pinned fields per type (a field shows in the issue sidebar only if pinned; set in the UI under Issue fields > field > Pin to types; readable via GraphQL `IssueType.pinnedFields`; max 10 per type):

| Type | Pinned fields |
|---|---|
| Requirement | Priority, Req ID, Req level, Req class, Verification method, Compliance |
| Verification | Priority, Start date, Target date, Req level, Verification method |
| Validation | Priority, Start date, Target date, Req level |
| Bug, Feature, Task, Work Package | Priority, Effort, Start date, Target date |
| Deliverable, Milestone | Priority, Start date, Target date |
| Risk, Action, RID | Priority, Target date |
| NCR/RFD/RFW | Priority, Target date, Req ID |
| Meeting | Start date |
| Issues without a type | Priority, Effort, Start date, Target date |

### Generic issue forms

- Live in the org repo `TotalViewSpace/.github`: Bug, Feature, Task, Requirement, Risk, Action, Meeting.
- Each sets `type:` and has no `projects:`; issues reach projects through the project's auto-add workflow (filter on repo and/or `prj:` label).
- `TotalViewSpace/.github` must stay public: with the repo private, the org forms did not appear in other repos; after making it public (13 Dec 2026) all 14 forms appear in MyView. Keep it free of confidential content.
- To verify: the auto-add workflow limit per project.

## 2. Repository level

- Code repos use the org forms; add a repo `ISSUE_TEMPLATE` folder only for forms specific to that code. A repo with its own folder ignores ALL org forms, so copy in the generic ones it still needs.
- Pure management projects (bids, studies, no code) share one repo, e.g. `TotalViewSpace/pm`, with a `prj: <name>` label per project, instead of a repo per project. It holds the management forms (Work Package, Deliverable, Milestone, RID, NCR).
- Project-specific classifiers that are not types stay as labels (e.g. Make-or-buy).

## 3. Project level

- Only contract or plan data: e.g. WBS code, WP type, Lead, Country, Contract phase, Milestone kind, Schedule path, Marking, Approval category, Deliverable no., DRD, Responsible member, Verification level, Model, Req status, Test result, Trace status, Module.
- Single-select options hold single clean values; qualifiers go in a "Field notes" section of the issue body. GitHub has no multi-select.
- Common Status for every project: Todo / In Progress / Blocked / In Review / Done / Obsolete; add a project-specific option only where needed (e.g. Failed for test campaigns).
- The [TEMPLATE] project (#3) is kept in line with this standard; new projects are copied from it and linked to their repository.
