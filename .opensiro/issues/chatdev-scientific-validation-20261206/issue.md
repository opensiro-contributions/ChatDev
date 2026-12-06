# ChatDev — independent research validation workflow (Opensiro roadmap)

**PLAN_ONLY · proposal-stage GO · research NEEDS_EVIDENCE · DRAFT — NOT PUBLISHED**

**One-sentence proposal:** Add a first-party scientific-validation workflow example that composes a separate read-only validator for research outputs, without adding a general-purpose runtime API or promising predictive advantage.

**Canonical decision receipt:** [roadmap.md](roadmap.md) — the single source of truth for pins, six-function dispositions, target, priorities and proposal gate.
**Technical companion:** [constructor-sufficiency.md](constructor-sufficiency.md) — source-backed construction and future validation contract.
**Working fork:** opensiro-contributions/ChatDev
**Case:** .opensiro/issues/chatdev-scientific-validation-20261206/

## 1. Why Opensiro and central accepted VSM assessment

The ACCEPTED HISTORICAL INDEX is a historical starting vector, not a quality score or a current-HEAD grade. VSM states are ownership categories, not quality ranks; they describe function ownership/evidence rather than a score. The current Index main pin is 042d1184dc00f41df41165aff670e0be1fbc9c22. The accepted assessment blob is cd9d1d08694aa812143914b1cbc06a26f59b0339, reviewed at source ref 4fb2db0ea90375ce1059f44fe03ffbd191a7a169 on 2026-09-15 under Profile 0.2.1 / Methodology 0.3.1.

**Accepted historical vector:** S1=A · S2=C · S3=— · S3*=— · S4=— · S5=—

**Current original source:** OpenBMB/ChatDev main at 464a681ba7bda869db97a50c5fa707c9a0fb57a0 (2026-10-30). It is eight commits ahead of the accepted review. The shipped deep_research_v1.yaml file is unchanged from the accepted review ref, so its Quality Reviewer was already present when the historical vector was assessed.

**Current methodology context:** public Profile 0.2.4 and Methodology 0.3.9 supersede the versions recorded in the historical assessment. The review is 82 days old. An Index-owned reassessment is recommended before making a current VSM-grade claim; this roadmap does not edit or regrade Index.

**Repository-wide audit:** The assessed boundary is ChatDev 2.0 / DevAll: agent nodes, graph and subgraph execution, workflow YAML examples, tool providers, MCP integration, Python and human nodes, session/artifact services, documentation, tests and CI. Legacy ChatDev 1.0, external MCP servers, external datasets and services, user-owned applications, contributor governance and OpenSiro itself are outside the boundary.

| Function | Historical state | Current source-backed owner / closure | Priority |
| --- | --- | --- | --- |
| **S1 · Operations** | A | Configured agent nodes execute bounded task decisions and tool calls through the first-party runtime. | Already A; no target |
| **S2 · Coordination** | C | Authored graph topology and optional MajorityVoteStrategy coordinate configured agents; voting reconciles peer outputs, not independent evidence. | Already C; no target |
| **S3 · Current management** | — | Graph/session machinery executes authored work. The Planner is task-local; no autonomous whole-system owner controls current priorities, resources and commitments. | Defer; no grounded P0 |
| **S3* · Independent audit** | — | Quality Reviewer reads the report, checks structure/citations and traces sources, then routes to Writer or Planner inside the same Deep Research workflow. It does not independently rerun numerical work against a separate held-out dataset. | P0 candidate: propose C |
| **S4 · Future adaptation** | — | Deep Research searches and synthesizes external sources for a task; no prospective environment model is returned into current system regulation. | Defer; no grounded P0 |
| **S5 · Identity and policy** | — | Developer/operator authors workflow roles, provider/model settings and ultimate policy outside the local runtime. | Parent-reserved boundary; no local target |

**Priority rationale:** S3* is selected because the existing user request directly identifies an independent-evidence problem, and ChatDev already ships a nearby reviewer workflow plus the orchestration seams needed to compose a distinct validator. This is a more coherent falsifiable experiment than adding an S3 manager without a source-specific current-control task. S4 is task-local research, S5 remains parent-owned, and S1/S2 already have accepted A/C paths.

**Deliberate exclusions / methodology challenge:** The selector's S3 hint is only a screening signal. Issue #739 proposes a third-party trust-score/spend-books integration; that alone does not close an S3 decision/effect/feedback path and is not the independent numerical validator requested in #714. The Quality Reviewer and majority voting must not be relabeled S3*. A routine QA stage in the same operational path is not automatically a complementary audit function.

**Contributor / maintainer interests:** Issue #714 is an observed user request with no comments at observation. Issues #739 and #705 also have no maintainer response. Maintainer priority is NOT_STATED; none of these requests is treated as maintainer endorsement.

## 2. Selected construction hypothesis and operator outcome

**Target transition:** S3*=— -> S3*=C

**Function-specific disturbance:** Research and implementation agents can produce numerical claims, predictions and reports without an independent actor rerunning the analysis against separately held-out evidence. The user request in OpenBMB/ChatDev#714 explicitly asks for data validation, preregistered hypotheses, independent deterministic execution, held-out evaluation data, artifact/version provenance, bounded retries and fail-closed report gates. Its reported experimental results remain author-reported, not independently verified.

**Proposed C capability (P0):** Add a first-party yaml_instance/scientific_validation.yaml reference workflow and concise guide. Reuse Deep Research for source collection, but add an Independent Validator subgraph whose only evaluation-data access is through a separate read-only remote MCP service. The service freezes and owns the evaluation dataset, independently executes deterministic checks, stores a durable run manifest, and returns a structured PASS/FAIL plus hashes and execution evidence. The graph permits final report generation only on a matching PASS. Failure, missing artifacts, hash mismatch, timeout or unavailable validator routes to bounded correction or explicit stop.

**Best native operator alternative:** Start from yaml_instance/deep_research_v1.yaml and deep_research_executor_sub.yaml for research collection. The current Quality Reviewer is useful for report structure and citation checks, but not enough for independent numerical validation. demo_mcp.yaml shows the closest external-tool seam; loop-counter/timer examples show bounded retry and time limits.

**Expected user benefit:** HYPOTHETICAL — make the evidence boundary and validation process reproducible across scientific workflows, while preserving “no advantage demonstrated” as a valid outcome. No predictive edge, accuracy gain, leakage prevention or cost saving is claimed.

**Architectural sufficiency argument:** Existing agent nodes, per-node tool scopes, MCP configuration, graph edges, subgraphs, loop nodes and artifact hooks provide most orchestration primitives. A separate remote validator can own the held-out dataset and execution environment without adding a new ChatDev runtime API. A first-party example is still missing: the shipped reviewer is same-workflow QA, local Python execution is not isolated, and current artifact hooks do not enforce an immutable run manifest. The remote MCP path has an open async tool-discovery issue (#709 / PR #713), which is a P1 prerequisite to verify.

## 3. Existing native work versus missing construction

**Track A — native coverage:** deep_research_v1.yaml includes a Quality Reviewer that reads the report, checks structure/citations, traces selected sources and routes defects back to Writer or Planner. deep_research_executor_sub.yaml supplies URL discovery and content retrieval. demo_mcp.yaml shows remote MCP tools. Graph edges and loop_counter/loop_timer support conditional routing and bounded retries. PythonNodeExecutor supports a timeout but writes into the shared code_workspace; utils/code_execution.py requires MAC_ALLOW_UNSAFE_CODE_EXECUTION=1 and explicitly says execution is not sandboxed. WorkspaceArtifactHook hashes changed files and registers attachments, while ArtifactEventQueue is session-scoped and ResultArchiver records logs/token use. None of these inspected paths supplies a separate held-out dataset, independent execution, immutable evidence manifest and fail-closed report gate together.

**Track B — independent on-top C construction:** a first-party scientific-validation YAML example composes an external read-only validator service through remote MCP, gives it a separate evidence/data boundary, and routes its structured verdict back into the workflow. The developer supplies the validator service and dataset custody; ChatDev supplies the reusable orchestration pattern.

**Distinctness and falsifier:** The proposal adds a specific independent audit pattern, not a second reviewer prompt. It is falsified if the current first-party distribution already enforces separate evaluation-data access, reproducible independent execution, immutable run evidence and a fail-closed return path. It is also falsified if a separate validator cannot lawfully own the data or cannot affect subsequent workflow operation.

**Proposed C-sufficiency verdict:** PROPOSED_C_SUFFICIENT at the architecture/template level, conditional on P1 MCP runtime verification and a developer-supplied independent validator. This is a proposal-stage design finding, not a shipped capability, test pass or changed Index grade.

## 4. Priorities and minimum sufficient result

- **P0:** Add yaml_instance/scientific_validation.yaml and a concise guide with a frozen pre-run spec, separate read-only evaluation service, independent deterministic validator, hash-bound manifest, machine-readable verdict, fail-closed final-report gate and bounded retry/stop path.
- **P1:** Resolve or verify MCP tool discovery in the actual async server path (#709 / PR #713) and add a mocked remote-validator integration test. Document and test external data custody, read-only access, deterministic execution, immutable manifest and timeout/retry behavior.
- **P2:** NONE. No second S3/S4/S5 subsystem is justified by this case.

The reference workflow must not silently fall back to the in-workflow Quality Reviewer when the independent validator is unavailable. A shared local Python workspace is not an acceptable substitute for a protected held-out dataset.

## 5. Proposed acceptance and stop gates

**Future positive test:** A valid frozen run produces a structured PASS, binds the dataset/workflow/model/code/prediction hashes to a durable manifest, and only then allows the final report to be generated. The report includes the validated metrics and manifest reference.

**Future negative test:** Missing outputs, wrong dataset hash, changed workflow/model ref, failed metric check, validator timeout or unavailable service blocks final report release. The graph takes a bounded retry or explicit stop path; it does not convert an incomplete run into PASS.

**Proposed falsifier:** A source-pinned demonstration that the current Deep Research reviewer and tools already enforce independent evaluation-data access, immutable evidence and a fail-closed numerical-result gate defeats the proposed C gap. A validator that shares mutable implementation/evaluation state or cannot return a consequential verdict also fails.

**Validation state:** NOT_RUN. The current case is a research-only proposal; no ChatDev source was changed and no new workflow was executed.

**Evidence boundary:** Issue #714 is an observed user request; its experimental outcomes are not independently verified. All proposed benefit is hypothetical. The accepted Index vector is historical and not a current reassessment.

## 6. Independent paths

**Original-native contribution:** Keep the discussion in the existing OpenBMB/ChatDev#714 rather than opening a duplicate original Issue. A source-grounded response comment is drafted in original-issue-draft.md. It is not published and requires separate exact approval.

**Profile / Skills:** No Profile or Methodology change is proposed. The current S3* distinction is applied as written: a routine checker or reviewer inside the same operational path is not automatically an independent audit.

**Domain fork:** NONE. The reference example should be domain-neutral; Mega-Sena is only an illustrative workload from #714. The predictive-indicator and combinatorial-covering tracks must remain separate. No betting, purchase, deployment or other external action is proposed.

## 7. Cost hypothesis

**Cost status:** NOT_MEASURED. A later matched experiment should compare the current Deep Research/manual-review path with the proposed template on the same frozen task and artifacts. Measure authoring effort, validator integration, review time, reruns, unsupported claims caught and maintenance cost; do not compare only model-token usage.

## 8. Decision / handoff

**Proposal-stage decision:** GO
**Research disposition:** NEEDS_EVIDENCE

**Decision reason / next permitted step:** The source has a credible first-party composition surface and a specific existing user request, but the independent validator path is not yet demonstrated. Persist the plan-only case, then stop at the owner/publication boundary. Do not implement, publish a comment, create an original Issue or change Index. A current Index reassessment is recommended and belongs to Index maintainers.

**Agent/developer handoff:** [constructor-sufficiency.md](constructor-sufficiency.md) and [roadmap.md](roadmap.md). Keep P0/P1/P2, target and verdict consistent across all case files.

**Rights and publication:** Original license is Apache-2.0; README welcomes Issues and PRs. No repository-level CLA/DCO, CONTRIBUTING, AI policy, human-only attestation or issue template was found in the inspected tree. This is not a permission grant. The working fork has Issues disabled (has_issues=false); do not enable them. The case starts DORMANT/PAUSE because the #58 issue-queue ACTIVE/ALLOW grant does not cover this candidate. No public fork Issue, original comment, original PR, code change, Index edit or authority grant is approved. Further case writes require attributable owner RESUME/ALLOW; outward publication also requires exact current-conversation approval of destination, action and full text.

**AI disclosure:** Prepared with AI assistance; native tests, utility and independent human review are not presumed.

**Public fork Issue title (draft only):** Roadmap: independent evidence validation workflow for ChatDev research agents
**Public fork Issue body (draft only):**
