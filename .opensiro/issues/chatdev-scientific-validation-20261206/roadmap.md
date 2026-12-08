# ChatDev roadmap receipt — independent research validation

- Receipt contract: proposal-gate
- Original repository: OpenBMB/ChatDev
- Original HEAD: 464a681ba7bda869db97a50c5fa707c9a0fb57a0
- Observed at: 2026-12-06
- Accepted Index assessment: https://github.com/opensiro/vsm-harness-index/blob/042d1184dc00f41df41165aff670e0be1fbc9c22/assessments/ch/chatdev.md
- Accepted assessment blob SHA: cd9d1d08694aa812143914b1cbc06a26f59b0339
- Accepted review ref: 4fb2db0ea90375ce1059f44fe03ffbd191a7a169
- Accepted reviewed at: 2026-09-15
- Accepted Profile version: 0.2.1
- Accepted Methodology version: 0.3.1
- Profile / Skills procedure: 0.2.1 / 0.3.1
- Current Profile version: 0.2.4
- Current Methodology version: 0.3.9
- Current Profile version-file SHA: abd410582dea1b6dcb53bcfd93921df71212b778
- Current Methodology version-file SHA: 940ac09aa677de91fee3cd51b88b8f0521d96cc0
- Current Index main pin: 042d1184dc00f41df41165aff670e0be1fbc9c22
- Current Upstream main pin: 570e3cfc4dffa5e9ef7b6e519f336262779b7598
- Upstream protocol version: 0.19.0
- Selector observation: 2026-12-06T15:40:43Z; 1,374 accepted included rows; 50/50 candidates probed; scan_complete=true; unknowns=0; ChatDev rank 1 in the sampled pool
- System in focus: ChatDev 2.0 / DevAll standard distribution on main, including first-party agent and workflow runtime, shipped YAML examples, built-in tools, MCP integration and supported developer-authored workflows. Excludes legacy ChatDev 1.0, external MCP services and data stores, user-owned applications/datasets, OpenSiro/maintainer governance and unverified external experimental results.
- Accepted VSM vector: S1=A · S2=C · S3=— · S3*=— · S4=— · S5=—
- Target transition: S3*=— -> S3*=C
- P0: Add a first-party scientific-validation YAML workflow and guide that composes an independent read-only evidence validator, deterministic result checks, hash-bound run manifest, fail-closed report gate and bounded retry/stop routing using existing ChatDev workflow/MCP seams.
- P1 dependencies: Resolve or verify MCP tool discovery in the async server path tracked by OpenBMB/ChatDev#709 and PR #713; add a mocked remote-validator integration test. The external validator and immutable evaluation-data custody are developer-supplied, not existing ChatDev services.
- P2 optional: NONE
- Proposed C construction: A first-party yaml_instance/scientific_validation.yaml reuses Deep Research for source collection but adds a separate Independent Validator subgraph with only read-only access to a remote MCP service. That service holds the frozen evaluation dataset outside the shared workspace, independently executes deterministic validation, and returns a machine-readable verdict plus dataset/code/workflow/model/seed/parameter/output hashes and execution evidence. Conditional edges allow final report generation only on a matching PASS; failure, missing evidence, timeout or unavailable validator routes to bounded correction or explicit stop. Human publication authority remains unchanged.
- C sufficiency falsifier: The proposal is unnecessary if current first-party code already provides an independently controlled validator with separate access to evaluation data, reproducible execution, immutable evidence and a fail-closed return into subsequent workflow operation. It is incomplete if the validator shares mutable implementation/evaluation state or its result does not gate later operation.
- Scenario basis: HYPOTHETICAL
- Proposal-stage decision: GO
- Research disposition: NEEDS_EVIDENCE
- Proposed validation: Future tests must show valid artifacts yield PASS before report release; missing outputs, wrong hashes, changed refs, failure or timeout block release; researcher/implementer cannot read held-out data; validator findings return to correction/stop; and “no advantage demonstrated” remains a valid result. Add a deterministic mock MCP server and test the actual async server route after #713 is resolved.
- Validation state: NOT_RUN
- Proposal falsifier: A source-pinned demonstration that the current Deep Research reviewer and tools already enforce independent evaluation-data access, immutable evidence and a fail-closed numerical-result gate would defeat the proposed C gap. Failure to establish lawful separate data custody or a real return path also defeats it.
- S1 disposition: ALREADY_A — agent nodes execute bounded task work through configured model/tool loops; no S1 target.
- S2 disposition: ALREADY_C — authored graph topologies and optional MajorityVoteStrategy provide a first-party coordination construction path; voting is not independent audit.
- S3 disposition: DEFER — graph execution, task planning, session state and spend telemetry do not establish an autonomous current manager of whole-system priorities, resources and commitments. Issue #739 is a third-party trust-score/spend-export suggestion, not a closed S3 owner/effect/feedback path.
- S3* disposition: P0_C_CANDIDATE — the shipped Quality Reviewer is in-workflow editorial/citation QA, not a separate evaluator of raw data and executed numerical outputs. A read-only independent validator plus evidence-bound report gate is the strongest proposed C path.
- S4 disposition: DEFER — Deep Research performs task-local web research and report synthesis; no closed prospective environment-intelligence loop changes current operation.
- S5 disposition: PARENT_RESERVED — developer/operator authors workflow roles, provider/model configuration and ultimate policy outside the local runtime; no local autonomous identity/policy owner is proposed.
- Result: PLAN_ONLY
- External issue: DRAFT — NOT PUBLISHED
- Cost status: NOT_MEASURED

- Repository-wide source map: README.md; yaml_instance/deep_research_v1.yaml; deep_research_executor_sub.yaml; demo_mcp.yaml; demo_loop_counter.yaml; demo_loop_timer.yaml; runtime/node/executor/python_executor.py; utils/code_execution.py; workflow/hooks/workspace_artifact.py; server/services/artifact_events.py; workflow/runtime/result_archiver.py; docs/user_guide/en/workflow_authoring.md; docs/user_guide/en/modules/tooling/mcp.md; .github/workflows/validate-yamls.yml; current tests and open Issues/PRs, all at original HEAD 464a681ba7bda869db97a50c5fa707c9a0fb57a0.
- Priority rationale: S3* is the strongest source-grounded P0 because #714 is a direct user request and current source has a partial reviewer plus composable external-tool/graph seams; S3 lacks a concrete current-management task, S4 remains task-local, and S5 is parent-reserved.

- Publication review source HEAD: 464a681ba7bda869db97a50c5fa707c9a0fb57a0
- Publication review action: original_issue_comment
- Publication review destination: https://github.com/OpenBMB/ChatDev/issues/714
- Publication review title SHA256: a49e2e51e4c0b28167cf6cf889470b2294a8719407147c78c940396c083d1a77
- Publication review history SHA256: 561aff6646c894003838fbb14f97c5254007e410e17136ef08dd6d0b145937ce
- Publication review resolution: REUSE_EXISTING
- Publication review rationale: On 2026-12-08, bounded gh discovery for the verified ChatDev fork and named archive found zero recorded publications, zero search errors and one overlap: https://github.com/OpenBMB/ChatDev/issues/714. Direct readback confirms OPEN, unlocked, zero comments, Issues enabled and Discussions disabled; publisher xLagerFeuer. The existing issue already requests independent execution and evidence gating. The additive reply supplies concrete shipped YAML/MCP/Python seams, their isolation limits, and the open async MCP dependency https://github.com/OpenBMB/ChatDev/pull/713. No separate Issue or global novelty is claimed. HISTORY_UNVERIFIED is the conservative non-original-Issue classifier; direct existing-thread review supplements it, not a waiver. Original HEAD and accepted assessment blob unchanged. Owner RESUME recorded 2026-12-08; publication still requires exact consent.

## Identity and pins

The current accepted Index row is chatdev / OpenBMB/ChatDev, status included, with historical review ref 4fb2db0ea90375ce1059f44fe03ffbd191a7a169. The accepted assessment is pinned in Index main 042d1184dc00f41df41165aff670e0be1fbc9c22; its blob SHA is cd9d1d08694aa812143914b1cbc06a26f59b0339. This vector is historical evidence, not a current-HEAD grade.

Current original main is 464a681ba7bda869db97a50c5fa707c9a0fb57a0, eight commits ahead of the accepted review. The deep_research_v1.yaml blob is unchanged between the accepted review ref and current HEAD (260c04f86b869e804dfdc8a9294f71f723b2a94c), so the Quality Reviewer discussed below already existed at the historical review. Post-review changes include code-execution security gates, workspace-boundary tests and Python/tooling changes.

The accepted review is 82 days old and used Profile 0.2.1 / Methodology 0.3.1. Current public versions are Profile 0.2.4 and Methodology 0.3.9. An Index-owned source-pinned reassessment is recommended before any current VSM-grade claim. This advisory does not invalidate the historical row, block this proposal or authorize an Index edit.

The selector ran from Upstream main 570e3cfc4dffa5e9ef7b6e519f336262779b7598 / protocol 0.19.0 against Index main 042d1184dc00f41df41165aff670e0be1fbc9c22. It completed 50/50 live candidate probes with zero unknowns. ChatDev ranked first in the sampled pool; the selector's S3 hint was non-binding. The six-function census below determines P0.

## Rights and authority

The original repository declares Apache-2.0. README.md welcomes community Issues and Pull Requests, including new workflow templates. No repository-level CONTRIBUTING, CLA, DCO, CODE_OF_CONDUCT, SECURITY, AGENTS.md, pull-request template or issue-template file was found in the inspected current tree. No explicit AI-contribution policy or human-only attestation was found; absence is not a permission grant. Prior merged community PRs show an external contribution route, but maintainers retain review and merge authority.

The original has Issues enabled. Existing Issue #714 is the correct discussion object, is open and had zero comments at observation. Do not create a duplicate original Issue. A source-grounded response is drafted in maintainer-comment-draft.md and is not published.

The matching public fork opensiro-contributions/ChatDev is verified as a fork of OpenBMB/ChatDev, with default branch main, admin/push permission and default HEAD equal to the pinned original HEAD. The fork has has_issues=false; do not enable Issues. Its opensiro/meta branch was absent before bootstrap. No matching case folder or alternate-named fork-local case was found.

This is a newly selected candidate, not an admitted Upstream #58 issue-queue case. The #58 ACTIVE/ALLOW decision does not apply. Initial state is DORMANT / PAUSE, with no fabricated owner event and last_event_id=null. The standing fork-creation instruction authorizes this first metadata bootstrap only. Owner RESUME on 2026-12-08 set ACTIVE/ALLOW in commit 6470bd852b1c3d287d99904c877d833e09dd0660. This authorizes scoped roadmap preparation only; no original comment, public fork Issue, PR, implementation or Index edit is authorized.

## Existing work / overlap

[OpenBMB/ChatDev#714](https://github.com/OpenBMB/ChatDev/issues/714) requests guidance or a minimal reusable scientific-validation workflow. Its author explicitly accepts “no advantage demonstrated” and asks for data validation, preregistered hypotheses, independent deterministic execution, held-out evaluation data, artifact/version provenance, bounded retries and fail-closed report gates. The issue reports local experimental results, but those are author-reported and not independently verified. This is an observed user request, not maintainer endorsement or proof of a product gap.

Adjacent leads:
- [#739](https://github.com/OpenBMB/ChatDev/issues/739) proposes a third-party trust-score and spend-books integration. It is not a first-party S3/S3* decision owner or numerical evidence validator.
- [#705](https://github.com/OpenBMB/ChatDev/issues/705) offers an unexecuted source-only security-compatibility pilot. Its author says ChatDev has not been scanned; it is not a vulnerability finding or shipped audit capability.
- No maintainer response or explicit maintainer priority was found on these issues. Maintainer interest is NOT_STATED.

Relevant PRs were OPEN with review required at observation, not shipped:
- [#713](https://github.com/OpenBMB/ChatDev/pull/713) fixes MCP tool discovery calling asyncio.run() inside an active event loop; linked to [#709](https://github.com/OpenBMB/ChatDev/issues/709). P1 for remote MCP.
- [#710](https://github.com/OpenBMB/ChatDev/pull/710) passes configured environment variables to Python nodes.
- [#720](https://github.com/OpenBMB/ChatDev/pull/720) preserves stdout and stderr separately on Python-node timeout.
- [#744](https://github.com/OpenBMB/ChatDev/pull/744) adds input validation and timeout handling to execute_code.
- [#756](https://github.com/OpenBMB/ChatDev/pull/756) proposes workflow/path and memory-storage hardening; it is not an isolated evaluation-data service.
- [#757](https://github.com/OpenBMB/ChatDev/pull/757) routes nested human prompts through the active session; it does not provide an independent validator.

The selector found the matching fork but no existing .opensiro/issues case. This case is plan-only and creates no .opensiro/contributions record.

## Function ownership

| Function | Historical Index state | Current source-backed owner / closure | Disposition |
| --- | --- | --- | --- |
| S1 | A | Configured agent nodes execute task-level decisions and tool calls through the first-party runtime. | Already A; no target |
| S2 | C | Authored graph topology and optional MajorityVoteStrategy coordinate configured agents; voting reconciles peer outputs but does not independently audit them. | Already C; no target |
| S3 | — | Graph/session machinery executes authored work. The Planner is task-local; no autonomous whole-system owner controls current priorities, resources and commitments. | Defer; no grounded P0 |
| S3* | — | Quality Reviewer reads the report, checks structure/citations and traces sources, then routes to Writer or Planner inside the same Deep Research workflow. It does not independently rerun numerical work against a separate held-out dataset. | P0 candidate: propose C |
| S4 | — | Deep Research searches and synthesizes external sources for a task, but no prospective environment model is returned into current system regulation. | Defer; no grounded P0 |
| S5 | — | Developer/operator authors workflow roles, provider/model settings and ultimate policy outside the local runtime. | Parent-reserved boundary; no local target |

The target is deliberately S3*, not S3. The audit decision concerns whether research claims and numerical artifacts are independently supported; it does not allocate current system resources or set organization-wide commitments. Final publication/deployment authority remains with the human/operator.

## Capability priority

S3* is selected because the existing user request directly identifies an independent-evidence problem, and ChatDev already ships a nearby reviewer workflow plus the orchestration seams needed to compose a distinct validator. This is a more coherent falsifiable experiment than adding an S3 manager without a source-specific current-control task. S4 is not selected because web research is task-local and there is no evidenced prospective adaptation need. S5 remains at the parent boundary. S1 and S2 already have accepted A/C paths.

The selector's S3 hint was only a screening signal. Issue #739 does not change the ranking: a seller-risk score or spend export alone does not close an S3 decision/effect/feedback path and is not the independent numerical validator requested in #714.

## Implementation options

### Track A — existing source

- yaml_instance/deep_research_v1.yaml is the closest first-party starting point. Its Quality Reviewer calls report_read, checks structure and citations, traces selected source URLs and routes issues back to Report Writer or Planner. This is useful editorial QA, not independent evaluation of raw data and executed numerical outputs.
- yaml_instance/deep_research_executor_sub.yaml provides URL discovery, parallel content retrieval and aggregation. It is a research-input subgraph, not a numerical validator.
- yaml_instance/demo_mcp.yaml demonstrates remote MCP configuration. ToolManager supports per-node function, remote MCP and local MCP tooling, allowing a separate validator node to receive a different tool set.
- Graph edges, subgraphs, loop_counter and loop_timer support explicit PASS/FAIL routing and bounded retry/stop paths.
- PythonNodeExecutor supports a timeout but writes into the shared code_workspace. utils/code_execution.py requires server-side MAC_ALLOW_UNSAFE_CODE_EXECUTION=1 and explicitly says execution is not sandboxed. This is not a safe boundary for a protected held-out dataset.
- WorkspaceArtifactHook hashes changed files and registers persistent attachments. ArtifactEventQueue exposes session-scoped events; ResultArchiver records execution logs and token usage. These surfaces do not enforce an immutable pre-run manifest or a read-only evaluation dataset.
- Current ToolManager calls asyncio.run() while discovering remote/local MCP tools. Issue #709 documents the running-loop failure; PR #713 is open and unmerged. Do not claim remote validator runtime verification until resolved and tested.

### Track B — independent on-top C construction

Add one first-party reference workflow, yaml_instance/scientific_validation.yaml, and a concise guide. Reuse Deep Research for source collection and synthesis, but put the independent evaluator behind a remote MCP service with separate data custody and tool permissions. The reference workflow defines the external validator contract and demonstrates the fail-closed route. No new general-purpose runtime API or first-party data-hosting service is proposed.

The evaluator service is supplied by the workflow developer/operator. It holds the final evaluation dataset read-only and outside the shared ChatDev workspace; receives frozen predictions and execution artifacts; runs deterministic validation in its own bounded environment; stores a durable run manifest; and returns a structured verdict and artifact hashes. The validator node cannot edit the implementation, predictions or evaluation dataset. The report writer sees only validated outputs and the verdict. The human/operator retains final publication authority.

### P0 — minimal complete construction

A runnable first-party YAML template and guide with this closed chain:

1. Freeze a pre-run specification: hypothesis, formula, tie-breaking, primary metric, baseline, stopping rule, dataset version/hash, workflow/model refs, seed and parameters.
2. Keep the final evaluation dataset in a separate read-only validator service; do not expose its tool or files to researcher/implementer nodes.
3. Preserve implementation outputs and predictions as named artifacts. The external validator independently checks schema, chronological/past-only constraints, group-count parity, metric computation, baseline comparison and output hashes.
4. Return a machine-readable PASS/FAIL plus execution evidence and a manifest binding relevant versions/hashes.
5. Route missing artifacts, hash mismatch, failed checks, timeout or unavailable validator to bounded retry or explicit stop. No silent fallback to the in-workflow Quality Reviewer.
6. Permit the final report only when the exact manifest is validated. “No advantage demonstrated” is a valid scientific result, not a failed workflow or positive edge.
7. Keep experimental indicators separate from production; no automatic betting, purchase, deployment or other external action.

### P1

Resolve or verify the MCP discovery issue in #709/#713 under the actual async server path, then add a mocked remote-validator integration test. The external service's data custody, read-only access, deterministic execution, immutable manifest and timeout/retry behavior must be documented and tested by the workflow author. If remote MCP cannot be used safely, stop rather than substituting the shared local Python workspace for held-out data.

### P2

NONE. No second S3/S4/S5 subsystem is justified by this case.

## Specification and domain alternatives

The reference example should be domain-neutral scientific validation, with Mega-Sena only an illustrative workload from #714. It must not encode lottery-specific assumptions or claim predictive power. The combinatorial-covering track and predictive-indicator track remain separate: exhaustive verification of a covering design does not establish a predictive edge for future draws.

Require a baseline matched to the actual question, a predeclared primary metric, chronological/past-only evaluation, uncertainty and multiple-comparison handling where applicable, and explicit counterexamples. Do not turn larger mean coverage into guaranteed prize improvement. A negative result is an acceptable validated result.

Alternatives:
- Reuse the current Quality Reviewer alone: insufficient; it reviews report text/citations in the same workflow and does not independently execute the analysis.
- Add a local Python node: insufficient for protected data isolation because it runs in the shared workspace and is explicitly not sandboxed.
- Use an external remote validator via MCP: preferred; the validator can own held-out data and execution while ChatDev owns orchestration and report gating.
- Use human-only manual review: valid parent-governed fallback, but not the proposed reusable autonomous C construction.

## Cost experiment

Cost status is NOT_MEASURED. No claim is made that the template reduces engineering time, improves accuracy or prevents leakage. A later matched experiment should compare the current Deep Research/manual-review path against the proposed template on the same frozen task and artifacts. Measure authoring effort, validator integration, review time, reruns, unsupported claims caught and maintenance cost; do not compare only model-token usage.

## Delivery and publication

This initial metadata bootstrap stores the four canonical case files and .opensiro/state.json on opensiro/meta. It does not create a product-code branch, .opensiro/contributions record, original Issue, public fork Issue, PR, comment, release or Index change.

The matching fork has Issues disabled (has_issues=false); do not enable them. Existing original Issue #714 is the preferred discussion destination, and maintainer-comment-draft.md is the exact unapproved comment. The initial DORMANT/PAUSE was superseded by the explicit 2026-12-08 owner RESUME. External publication requires separate exact approval.

An Index reassessment is recommended because the accepted review is older than 30 days and current Profile/Methodology versions have advanced. Index owns that reassessment; this roadmap neither performs nor implies it.

## Parallel contribution-on-top review

- Evaluation object: a first-party reusable scientific-validation workflow pattern in ChatDev 2.0 / DevAll, not the Mega-Sena dashboard, its prediction rule or a general compliance product.
- Existing-work overlap: Deep Research provides a report reviewer; Python nodes, MCP, graph routing, loop nodes and artifact hooks provide partial building blocks. None of the inspected shipped paths combines a separate held-out dataset, independent execution, immutable evidence manifest and fail-closed report gate.
- Our on-top contribution: a source-native yaml_instance/scientific_validation.yaml reference workflow and concise guide that compose the missing independent-audit path without a new runtime API.
- Incremental benefit: HYPOTHETICAL — make the intended independent evidence boundary reproducible and reusable while preserving “no advantage demonstrated” as a valid result. No measured improvement or cost saving is claimed.
- Decision scope: GO + NEEDS_EVIDENCE for a plan-only first-party C proposal; no implementation authorization, external publication approval, current Index grade or maintainer-priority claim.
