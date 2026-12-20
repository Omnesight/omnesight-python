---
name: omnesight-python
description: Integrate and verify the Omnesight Python SDK (`omnesight` >= 1.1.0 / 1.2.0) for Sandalfon SINDy ODE discovery, Hackmalim continuous-time control, SCADA/IoT telemetry ingestion, cross-ledger ERP reconciliation, and Supervised Action Protocol (SAP) approvals. Use when writing Python integrations, offline sandbox tests (`sandbox=True`), or FastAPI/AsyncIO pipelines against Omnesight.
---

# Omnesight Python SDK Integration Guide

Use this skill whenever integrating or debugging `omnesight` (`omnesight-python`) inside a Python repository.

## 1. Installation & Environment

```bash
pip install omnesight
```

Supported env vars (automatically resolved by `Omnesight()` / `AsyncOmnesight()` when omitted):
- `OMNESIGHT_API_KEY`: API key (`omne_live_...` for production; `omne_sandbox_...` or `omne_test_...` auto-enables offline sandbox)
- `OMNESIGHT_BASE_URL`: Gateway URL (SDK default: `https://mlops-api.omnesight.com`; set to your single-tenant VPC or air-gapped endpoint in enterprise deployments)
- `OMNESIGHT_SANDBOX`: Set to `1`, `true`, or `yes` to force offline deterministic sandbox mode without network calls

## 2. Start Offline First (`sandbox=True`)

Always validate schema wiring and integration logic locally with `sandbox=True` before touching live gateways:

```python
from omnesight import Omnesight

client = Omnesight(sandbox=True)

# 1. Sandalfon v1.0 (SINDy ODE discovery + FFT precursors + Popperian permutation check)
discovery = client.sandalfon.discover(preset="thermal_runaway")
assert discovery.hypothesis_test["z_score"] is not None

# 2. Hackmalim v1.0 (Liquid ODE + Kirchhoff PI-GNN + Causal SAT Guardrail)
control = client.hackmalim.infer(shock_amplitude=1.45, leak_node=2)
assert control.enterprise_guardrail["is_approved"] is not None

# 3. Cross-ledger ERP / switch reconciliation
discrepancies = client.reconciliation.scan_discrepancies(erp_system="AMPLITUDE")
```

## 3. Production Sync & Async Usage

```python
import asyncio
from omnesight import AsyncOmnesight, Omnesight
from omnesight.models import ActionApprovalRequest

# Sync (reads OMNESIGHT_API_KEY & OMNESIGHT_BASE_URL from env if omitted)
client = Omnesight(base_url="https://mlops-api.omnesight.com", timeout=60.0)

batch = client.telemetry.ingest(
    stream_id="freight-corridor-lagos-kano",
    records=[{"device_id": "TRUCK-GPS-104", "metric": "cargo_seal_integrity", "value": 1.0}],
)

# Supervised Action Protocol (SAP) human-in-the-loop approval
action = client.actions.get_status("ACT-88492")
client.actions.submit_decision(
    ActionApprovalRequest(
        action_id="ACT-88492",
        action_type="ERP_LEDGER_WRITE",
        target_entity="PO-77189",
        decision="APPROVE",
        supervisor_id="SUP-MAV-01",
        supervisor_notes="Verified against physical proof",
    )
)

# AsyncIO for high-throughput pipelines / FastAPI
async def ingest_async(records: list[dict]) -> str:
    async with AsyncOmnesight() as async_client:
        res = await async_client.telemetry.ingest(stream_id="scada-alpha", records=records)
        return res.batch_id
```

## 4. Common Pitfalls & Error Handling

Always catch typed exceptions from `omnesight.exceptions` instead of bare `Exception`:
- `AuthenticationError` (`401` / `403`): missing or invalid `OMNESIGHT_API_KEY`.
- `PolicyViolationError` (`422`): request violated schema contracts or causal SAT guardrails — **never silently retry a 422**. Log `target_entity` and escalate to human supervisor review.
- `RateLimitError` (`429`): apply backoff or reduce batch frequency.
- `NotFoundError` (`404`) / `InternalServerError` (`5xx`).
- Never send sensitive production ledgers to public endpoints when targeting an enterprise VPC — always verify `OMNESIGHT_BASE_URL` explicitly in deployment config.
