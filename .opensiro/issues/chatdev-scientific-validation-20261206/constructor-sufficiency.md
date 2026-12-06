# ChatDev — independent research audit technical contract

**Canonical storage:** opensiro-contributions/ChatDev@opensiro/meta:.opensiro/issues/chatdev-scientific-validation-20261206/constructor-sufficiency.md.
**Level 1 / Human decision Issue:** [issue.md](issue.md).
**Canonical decision receipt:** [roadmap.md](roadmap.md) — owns historical Index vector, six-function dispositions, target, P0/P1/P2, proposal/research verdict and evidence pins. No second six-row assessment table is reproduced here.
**Stage:** PLAN_ONLY / HYPOTHESIS → PROPOSAL-STAGE → future VALIDATED (separate). **DRAFT — NOT PUBLISHED**; proposed code/tests are NOT_RUN, not shipped and not an Index reassessment.

## 1. Function-specific construction boundary and methodology checks

**Source and mode boundary:** Current OpenBMB/ChatDev main is 464a681ba7bda869db97a50c5fa707c9a0fb57a0. System in focus is ChatDev 2.0 / DevAll: agent and graph runtime, YAML workflow examples, built-in tools, Python/human nodes, MCP integration, artifact/session services, docs, tests and CI. Exclude legacy ChatDev 1.0, external MCP services and data stores, user-owned datasets, OpenSiro governance and author-reported experimental outcomes. The accepted Index assessment is historical, pinned in roadmap.md; current Profile 0.2.4 / Methodology 0.3.9 are newer than the accepted Profile 0.2.1 / Methodology 0.3.1.

**Target transition:** S3*=— -> S3*=C

**Six-function dependencies (S1/S2/S3/S3*/S4/S5):** Use the six dispositions in roadmap.md. S1=A and S2=C are existing accepted paths; S3 is not a whole-system current manager; S3* is the selected independent-evidence audit target; S4 is task-local research rather than prospective adaptation; S5 identity and ultimate policy remain parent-authored. The validator must not acquire S3 resource-allocation or S5 policy authority.

**Function witness:** The disturbance is a research/implementation path that can produce numerical claims without a separate actor rerunning the analysis against held-out evidence. The decisive S3* choice is whether the evidence bundle supports PASS or FAIL. The developer-composed validator service owns that audit verdict; ChatDev nodes only transport the request, enforce routing and expose the result. PASS permits a report; FAIL, missing evidence or timeout blocks it and returns findings to correction or stop. Final publication/deployment remains with the human/operator.

**Counterfactual owner test:** Remove the independent validator while leaving graph transport, the Quality Reviewer and artifact hooks in place. The same report can still be written and reviewed for citations, but no independent actor has the held-out data and execution authority to reproduce the numerical result. The proposed C is missing if the external validator is absent, shares mutable state with the implementation, or cannot block later report generation.

**Possible methodological negative control:** S1 and S2 already have accepted A/C paths. S3 and S4 are not promoted merely because the workflow has a Planner or web search. S5 remains parent-authored; no local policy subsystem is proposed. These are boundary controls, not evidence that maintainers explicitly intended permanent omissions.

**Contributor / maintainer priorities:** NOT_STATED. Issue #714 is a user request with no comments at observation; no maintainer endorsement is inferred.

## 2. Source-pinned baseline and parallel native Track A / on-top Track B

**Original native workflow:** A configured researcher/implementer agent performs task work, the Deep Research workflow collects sources and writes a report, and the Quality Reviewer checks report structure/citations and routes findings to Writer or Planner. The first-party graph is authored in YAML and can use agents, Python, human nodes, subgraphs, tools and conditional edges.

**Closest existing solution:** yaml_instance/deep_research_v1.yaml plus yaml_instance/deep_research_executor_sub.yaml is the closest native research path. It already has a Quality Reviewer, but the reviewer remains inside the same operational workflow and does not independently execute the analysis against a separately held-out dataset. demo_mcp.yaml shows remote MCP integration; demo_loop_counter.yaml and demo_loop_timer.yaml show bounded loop controls.

**Relevant original Issues/PRs:** [#714](https://github.com/OpenBMB/ChatDev/issues/714) is the direct scientific-validation request and remains ISSUE_ONLY. [#739](https://github.com/OpenBMB/ChatDev/issues/739) is a third-party trust-score/spend integration suggestion, not equivalent audit closure. [#705](https://github.com/OpenBMB/ChatDev/issues/705) is an unexecuted security-pilot offer. Open PRs #713, #710, #720, #744, #756 and #757 remain OPEN / REVIEW_REQUIRED at observation; none is treated as shipped. #713 addresses the MCP async event-loop failure and is a P1 dependency.

| Required C link or real operator outcome | Track A: current shipped/Issue/PR coverage + evidence | Track B: smallest missing native integration or NONE | What would disprove this proposed need? |
| --- | --- | --- | --- |
| Independent decision right over actual numerical evidence | Quality Reviewer reads report/citations in the same graph; no held-out evaluator is present. | A separate validator service and node with its own read-only dataset/tool scope, returning structured PASS/FAIL. | Existing shipped reviewer already reruns numerical work against separate data and can independently reject it. |
| Lawful data boundary and returned effect | Python nodes share code_workspace; code execution is opt-in and not sandboxed. Artifact hooks hash changed files but do not freeze an immutable run manifest. | External validator owns the held-out data and execution environment; a hash-bound manifest and graph gate route PASS to report, FAIL to correction/stop. | Current source already enforces read-only dataset isolation, immutable evidence and fail-closed routing. |
| Bounded execution and tool availability | Loop nodes exist; MCP tool discovery has an open async-loop defect documented in #709 / PR #713. | Verify/fix MCP discovery in the real server path and add a mocked validator integration test. | Remote MCP is already reliable and tested in the intended async server path, with no remaining integration gap. |

**On-top distinctness:** Track A supplies orchestration primitives and an editorial reviewer, but the inspected shipped path does not combine separate evaluation-data custody, independent execution, immutable evidence and fail-closed report release. Track B adds one first-party reference workflow, not a second reviewer prompt or new runtime API. The original #714 request is a starting point for the example, not maintainer endorsement.

**Source ambiguity / rights blockers:** Apache-2.0 is declared and README welcomes community PRs. No repository-level CLA/DCO, CONTRIBUTING, AI policy, human-only attestation or issue template was found in the inspected tree; absence is not a grant of rights. Remote MCP has a known open integration issue. The matching fork has Issues disabled and starts DORMANT/PAUSE; no external publication or follow-on metadata write is authorized.

## 3. Minimal complete S3* first-party C construction

**Required property:** A first-party scientific-validation workflow pattern that lets a developer compose an independent audit owner with legitimate read-only evidence access and a consequential PASS/FAIL return. Generic tool hooks alone are not presented as an already-closed audit function.

| Necessary native component or port | Existing file/API and evidence | Smallest proposed edit / developer integration | Legitimate owner, effect and return |
| --- | --- | --- | --- |
| Research/source collection | yaml_instance/deep_research_v1.yaml and deep_research_executor_sub.yaml. | Reuse the current research path; do not rebuild it. | Researcher/implementer creates candidate work, not the audit verdict. |
| Independent evidence execution | demo_mcp.yaml and per-node MCP tooling in runtime/node/agent/tool/tool_manager.py. | Add an Independent Validator node with a remote MCP tool that exposes only frozen evaluation data and validator operations. Developer supplies the separate service and read-only dataset. | Validator service owns deterministic audit decision; it cannot edit implementation, predictions or held-out data. |
| Evidence binding and gate | WorkspaceArtifactHook, ArtifactEventQueue, ResultArchiver, graph conditional edges and loop nodes. | External validator stores durable manifest and returns hashes/verdict; YAML gate releases report only on exact PASS, otherwise bounded retry/stop. | PASS/FAIL changes later workflow; findings return to Writer/Planner; human retains publication authority. |

**Native-specific design advice:** Keep the two current research tracks separate if the example uses them: exhaustive combinatorial-cover verification does not establish a predictive edge. Freeze the hypothesis, formula, primary metric, baseline, data version/hash, workflow/model refs, seed and parameters before evaluation. Keep the final evaluation dataset outside the shared ChatDev workspace and do not expose its MCP tool to researcher/implementer nodes. Do not treat the current Quality Reviewer or majority vote as the independent validator.

**Architectural C-sufficiency argument:** Three paths were compared. (1) Reuse Quality Reviewer alone: rejected because it checks report text and citations inside the same workflow and does not rerun numerical work against held-out evidence. (2) Add a local Python node: rejected for protected evaluation data because PythonNodeExecutor writes into shared code_workspace, requires server-side MAC_ALLOW_UNSAFE_CODE_EXECUTION=1, and utils/code_execution.py explicitly says execution is not sandboxed. (3) Use a separate remote MCP validator: preferred because the external service can own held-out data, execution environment and durable manifest while ChatDev owns workflow orchestration and report gating. This uses existing first-party MCP and graph mechanisms; the missing first-party contribution is a complete reusable reference YAML and guide. It depends on resolving or verifying the async MCP discovery defect (#709/#713). A new general-purpose runtime API is not justified unless the remote composition cannot be made reliable.

**Explicit non-goals:** No S3 current manager, no S4 environment controller, no S5 identity/policy subsystem, no blanket parent authority, no autonomous publication/deployment, no lottery-specific predictor and no Index grade change.

**Implementation dependency graph:** Verify/fix MCP discovery in the actual async server route and add a mocked integration test (P1) → add the domain-neutral scientific-validation YAML and guide (P0) → validate YAML in CI and test positive/negative report gates with a mock validator. External validator/data custody is developer-supplied. If remote MCP cannot be used safely, stop rather than substituting shared local Python execution for protected data.

## 4. Priorities, optional alternative and stopping rules

**P0 and P1:** P0 is the first-party YAML example and guide with frozen pre-run spec, separate read-only evaluation service, independent deterministic validator, hash-bound manifest, machine-readable verdict, fail-closed final-report gate and bounded retry/stop path. P1 is MCP async-path verification/fix (#709/#713) and a mocked remote-validator integration test. The external service must document read-only data custody, deterministic execution, immutable manifest and timeout/retry behavior.

**P2:** NONE. The six-function screen does not justify a second S3/S4/S5 subsystem.

**Alternative path:** A human-only manual review is a legitimate parent-governed fallback if no separate validator service is available. It does not satisfy the proposed reusable autonomous C construction. The current Quality Reviewer remains useful for editorial/citation checks and should be retained, not relabeled.

**Stop:** Stop if a source-pinned current implementation already provides independent held-out-data execution, immutable evidence and fail-closed report gating; if the validator cannot lawfully own the evidence boundary; if remote MCP cannot be made reliable; or if the verdict does not affect later workflow. Do not convert an unmeasured benefit into NO_GO.

## 5. Future source-native acceptance — derive tests, do not copy a matrix

**Native test commands and entry points:** Current CI runs the command uv run python tools/validate_all_yamls.py from .github/workflows/validate-yamls.yml. This validates YAML configuration only; it is not an end-to-end scientific-validation test. No test was run for this plan-only case. A deterministic mock MCP server and actual async server-route integration test are proposed after #713 is resolved.

**Positive functional closure:** A valid frozen run produces a structured PASS, binds dataset/workflow/model/code/prediction hashes to a durable manifest, and only then allows the final report to be generated. The report includes validated metrics and manifest reference.

**Independent alternative (where applicable):** A validator result from a distinct evaluator/service must be able to differ from the researcher/implementer claim. The workflow must route that disagreement to correction or stop rather than accepting majority vote or self-review as a substitute.

**Negative authority and compatibility (where applicable):** Missing dataset access, missing output, wrong hash, changed workflow/model ref, failed metric, timeout, unavailable MCP service or invalid validator credentials must not produce PASS or release a report. A valid “no advantage demonstrated” result remains reportable.

**Matched native alternative:** Run the same frozen task and artifacts through current Deep Research plus manual Quality Reviewer, then through the proposed template. Compare authoring/integration effort, review time, reruns, unsupported claims caught and maintenance cost. No cost or accuracy improvement is claimed before measurement.

| Proposed native case | Real source-supported setup / command | Expected effect and return | Falsifier or stop |
| --- | --- | --- | --- |
| Valid evidence bundle | Proposed workflow plus deterministic mock remote validator; YAML validation command exists in CI. | PASS binds data/code/workflow/model/prediction hashes; final report is released. | Report can be released without matching PASS. |
| Missing or altered evidence | Mock validator receives missing output or mismatched dataset hash. | FAIL routes to correction/stop; no final report. | Gate accepts stale or incomplete evidence. |
| Dataset separation | Researcher/implementer nodes lack validator tool; validator service holds held-out data. | Attempts to read held-out data from research nodes are denied; validator can evaluate saved predictions. | Research nodes can read or mutate held-out dataset. |
| Timeout / MCP failure | Mock remote validator delays or returns unavailable; exercise bounded loop/timer path. | Workflow records incomplete state and stops after bounded attempts. | Silent fallback or unbounded retry produces a report. |
| Negative scientific result | Validator confirms methodology but detects no advantage over baseline. | Report records the negative result without converting it into a positive claim. | Workflow treats absence of advantage as PASS for a predictive claim. |

All proposed tests are NOT_RUN. The existing CI command is not evidence that the new workflow works.

## 6. Proposal verdict, falsification, evidence ownership and handoff

**Proposal-stage decision:** GO
**Research disposition:** NEEDS_EVIDENCE

GO + NEEDS_EVIDENCE is valid here: the source-grounded proposed C constructor is architecturally plausible, but the reference workflow, MCP integration test and external validator have not been implemented or executed. GO is not implementation authorization, a test pass or maintainer adoption.

**Primary falsifier:** The proposal fails if current shipped source already provides a separate validator with held-out data, reproducible execution, immutable manifest and consequential report gate, or if the remote validator cannot be isolated from mutable research/implementation state. **Validation state:** NOT_RUN, as recorded in roadmap.md.

**Ownership of truth:** Profile owns VSM semantics; Skills owns classification method; Index owns accepted assessments and future grade changes; OpenBMB/ChatDev maintainers own implementation and adoption decisions; the external validator owner controls its data custody and execution; roadmap.md owns this case's structured research decisions.

**Cost status:** NOT_MEASURED.
**Next permitted action:** The initial case bootstrap is the only authorized metadata write. The fork starts DORMANT/PAUSE because the #58 issue-queue grant does not cover this candidate. Further case writes require attributable owner RESUME/ALLOW. Original Issue #714 comment publication requires separate exact approval; the matching fork has Issues disabled and they must not be enabled.

**Human backlink:** [issue.md](issue.md); **case receipt:** [roadmap.md](roadmap.md).

No original external Issue/comment/PR, public fork Issue/PR, product code, new authority grant or Index revision is implied. Publication needs distinct exact current-conversation approval. **AI disclosure:** Prepared with AI assistance, without presumed native test execution or independent review.
