# TokenJugaad

A FinOps-for-AI dashboard (TokenJugaad) that finds where an LLM / AI agent bill leaks — and what to fix first.

**Live demo:** https://ash-byte18.github.io/AI-guardian-bill/

## The problem

Companies are adopting LLMs fast, but nobody tracks where the AI bill leaks:

- Duplicate prompts sent again and again without caching
- Expensive flagship models doing simple, mini-model work
- AI agents stuck in loops, burning tokens step after step
- Context bloat, retry storms, and idle provisioned capacity

Cloud cost tools do not catch this, because AI cost is per token, per prompt, per agent step.

## What it does

- Flags **12 leak types** with evidence, confidence, and money at stake for each finding
- Demo workspace: **$32,400/month AI bill, $14,273/month recoverable (44% waste)**
  - _Demo data is clearly labelled demo. No real company savings are claimed._
- Copyable fix snippet for every finding (prompt caching, model routing, agent loop cap, context trim, and more)
- Filter / search / sort findings, build a savings plan with live totals
- USD / INR toggle, CSV report download, Slack-ready summary
- **What-if simulator:** change cache hit rate, model routing, loop cap, and context trim to see savings before changing anything
- **Log analyser:** paste JSON/CSV usage logs and the same rules engine analyses them in-browser — no API key, no credentials shared
- Guardrail config generator

## How detection works

Examples of the rules:

- **Duplicate prompts:** same prompt hash + same model, repeated in a window with no cache hit
- **Model overkill:** flagship model used for short, simple tasks that a mini model can handle
- **Agent loops:** same tool/step repeated far beyond a sane iteration cap (demo finding: 214 iterations)
- **Context bloat:** very large context sent on every call when only a small part is used
- **Retry storms:** repeated failed calls with no backoff

Every finding carries a confidence score. The tool suggests fixes; it does not auto-delete or auto-change anything.

## Production architecture

```
Usage logs / provider APIs
        |
EventBridge (schedule) -> Lambda (boto3 / provider SDK, read-only)
        |
Rules engine -> findings store -> dashboard + alerts (Slack / email)
        |
Guardrails: cache policy, model routing, loop cap, budget alerts
```

Read-only access only. No API keys or credentials are stored in the dashboard.

## Companion project

**Cloud Cost Waste Detector** — the same FinOps idea for idle AWS resources (idle EC2, unattached EBS, old snapshots, unused Elastic IPs). Together they cover both cloud spend and AI spend.

## Built by

Ashmit Singh — CS undergraduate, GLA University. AWS, Java, DSA.
AWS Builder Center: @ash565
LinkedIn: https://www.linkedin.com/in/ashmit-singh-980981313/
