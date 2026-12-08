The closest starting point is the shipped [deep_research_v1.yaml](https://github.com/OpenBMB/ChatDev/blob/464a681ba7bda869db97a50c5fa707c9a0fb57a0/yaml_instance/deep_research_v1.yaml), together with [deep_research_executor_sub.yaml](https://github.com/OpenBMB/ChatDev/blob/464a681ba7bda869db97a50c5fa707c9a0fb57a0/yaml_instance/deep_research_executor_sub.yaml) for source collection. The existing Quality Reviewer reads the report, checks structure and citations, traces selected source URLs, and routes issues back to Report Writer or Planner. That is useful editorial QA, but it does not independently execute the numerical analysis or isolate a held-out evaluation dataset.

For the workflow you describe, I would keep the researcher/implementer path and add a separate Independent Validator subgraph:

1. Freeze the pre-run specification, dataset version/hash, workflow/model refs, seed and parameters before evaluation.
2. Keep the final evaluation dataset in a separate read-only validator service. Do not expose that dataset or its tool to researcher/implementer nodes.
3. Call the validator through a remote MCP tool with a separate tool scope. It should independently execute deterministic checks against saved predictions and outputs, then return a machine-readable PASS/FAIL, metrics, execution evidence and artifact hashes.
4. Route missing artifacts, hash mismatches, failed checks, timeouts or validator unavailability to bounded retry or explicit stop. Use a deterministic condition that checks the validator receipt against the frozen manifest, not a model-generated PASS string. Only a matching PASS should allow final report generation.
5. Keep “no advantage demonstrated” as a valid scientific result. A workflow can pass methodological validation while finding no predictive edge.

The existing MCP integration, conditional graph edges, loop_counter/loop_timer nodes and artifact hooks are useful building blocks. However, the local Python node is not a sandbox: current code execution requires server-side opt-in and writes into the shared workflow workspace. Artifact events hash changed files, but do not by themselves enforce a read-only evaluation dataset or immutable run manifest. For protected evaluation data, the validator should own the dataset and execution environment outside that workspace.

There is also a current MCP integration dependency: issue #709 documents tool discovery calling asyncio.run() inside an active event loop, and PR #713 is open but not merged. Verify or resolve that path before relying on remote MCP in the server execution route.

A domain-neutral yaml_instance/scientific_validation.yaml example could demonstrate this composition without adding a new general-purpose runtime API. The validator service, held-out data custody and durable manifest would remain developer-supplied. I would not treat the current Quality Reviewer or majority voting as an independent numerical validator.

Would a small, domain-neutral reference workflow with a mocked validator be a useful starting point? This is a proposed architecture, not a tested integration or a claim of predictive advantage.

Prepared with AI assistance as part of the OpenSiro architecture research.
