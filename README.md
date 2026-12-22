# Krish Dangi

I build and evaluate AI-powered systems with a focus on agent reliability, fault injection, LLM evaluation and human-in-the-loop workflows. Currently seeking junior AI engineering opportunities.

## [AgentChaos](https://github.com/KrishDangi80/agentchaos)

A Python CLI and SDK that injects faults into simulated tools, narrows down failing combinations and saves cases for replay.

In a [local Qwen3 experiment](https://github.com/KrishDangi80/agentchaos/blob/master/benchmarks/m6d.md), a timeout plus stale stock produced **0/5 recoveries with a shared retry and 5/5 with per-tool retries**. Those counts describe one fixed scenario on one model.

[Windows and Ubuntu CI](https://github.com/KrishDangi80/agentchaos/actions/runs/50456289786) · [Architecture](https://github.com/KrishDangi80/agentchaos/blob/master/ARCHITECTURE.md)

## [ResolveAI](https://github.com/KrishDangi80/resolveai)

A FastAPI, PostgreSQL and React application for simulated refunds. Customers can inspect policy citations and confirm a request. A reviewer approves it before a separate execution step.

[Try the scripted demo](https://resolveai-seqf.onrender.com) · [Follow a lost response to a recovered receipt](https://github.com/KrishDangi80/resolveai/tree/master/evidence/release)

The public demo stops at pending review. All orders are synthetic and no money moves. I used AgentChaos to [test the read-only workflow](https://github.com/KrishDangi80/resolveai/tree/master/evidence/m4) and PostgreSQL tests to check the refund ledger.
