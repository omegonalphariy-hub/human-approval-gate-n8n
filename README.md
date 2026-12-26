# Deterministic Human-in-the-Loop Approval Gate for AI Agents & n8n

A system prompt saying *"ask before transferring funds or deleting records"* is a request, not a control. Models skip instructions under long context or get steered around them via prompt injection.

This repository provides a **free n8n workflow template and webhook contract** to move approval enforcement out of the LLM prompt and onto a deterministic execution gate: risky tool calls pause, send an interactive Approve/Deny card to Telegram, and **default to `deny` on timeout**.

![Approval Gate Demo](assets/demo.gif)

---

## How It Works

1. **Propose, Don't Execute:** Your AI agent prepares a structured tool payload instead of calling production APIs directly.
2. **Pause & Gate:** n8n sends the action details and `$execution.resumeUrl` to `/api/v1/approvals/request` and pauses at a `Wait` node.
3. **Human Verification:** A designated approver receives a Telegram card with the exact action, description, structured context, and timeout window.
4. **Deterministic Resume:** Only an explicit tap from an allowlisted Telegram user ID returns `"status": "APPROVED"` to the resume webhook. Silence, expiry, or rejection routes to `Action Denied`.

---

## Free Quickstart: n8n Workflow & API Contract

This repo includes an import-ready n8n template (`n8n-approval-workflow.json`) that works with any backend implementing the contract below.

### 1. Import into n8n
1. Download [`n8n-approval-workflow.json`](./n8n-approval-workflow.json).
2. In n8n, open **Workflows → Import from File**.
3. Open the **Request Human Approval** node and set your `X-API-Key` header, `telegram_chat_id`, and gateway URL (default: `http://localhost:8000/api/v1/approvals/request`).

### 2. Gateway Request Contract (`POST /api/v1/approvals/request`)
**Headers:**
```http
Content-Type: application/json
X-API-Key: ag_live_YOUR_API_KEY_HERE
```

**Body:**
```json
{
  "action": "transfer_funds",
  "description": "Transfer $5,000 to Vendor (Invoice #4092)",
  "context": {
    "amount": "$5,000",
    "invoice": "#4092"
  },
  "timeout_seconds": 300,
  "telegram_chat_id": "YOUR_TELEGRAM_CHAT_ID",
  "callback_url": "https://your-n8n-instance/webhook-waiting/..."
}
```

### 3. Resume Callback Payload (`POST` to `callback_url`)
```json
{
  "approval_id": "apr_8f92a1c4",
  "status": "APPROVED",
  "approved_by": "123456789",
  "decided_at": "2026-12-22T11:15:30Z"
}
```
The **Is Approved?** node checks strictly for `{{ $json.body.status }} === "APPROVED"`. The **Wait** node also enforces a 6-minute `Limit Wait Time` failsafe on top of the gateway's 300s TTL, so any other status, expired timeout, or missed callback routes to **Action Denied**.

---

## Self-Hosted Docker Gateway ($19) — Skip the Boilerplate

Building an approval endpoint takes 20 minutes; hardening it against edge cases takes a weekend. If you don't want to maintain state, timeout workers, and webhook security yourself, grab the pre-built **Approval Gate v1.0** Docker package:

* **Atomic Idempotency:** SQLite conditional transitions (`UPDATE ... WHERE status='pending'`) ensure double-taps or retried webhooks never trigger duplicate side effects.
* **Strict Caller Allowlist:** Validates `callback_query.from.id` against permitted Telegram approvers so unauthorized chat members cannot approve actions.
* **SSRF Protection on Callbacks:** Resolves `callback_url` hosts and blocks private, loopback, link-local IPs, non-HTTPS schemes, and open redirects.
* **Background TTL Reaper:** Automatically expires stale requests after `timeout_seconds` and disables chat buttons so late clicks cannot resurrect old runs.
* **Audit Trail Out of the Box:** Persists `approval_id`, exact payload context, approver ID, and timestamps in SQLite.

👉 **Get the Docker image + source bundle:** [Gumroad ($19)](https://aironspire.gumroad.com/l/approval-gate) | [Whop ($19)](https://whop.com/aironsaid/approval-gate-v1-0-self-hosted-human-in-the-loop-approval-for-n8n-ai-agents/)  
📖 **Architecture Deep-Dive:** [How to Add Human-in-the-Loop Approval to n8n Workflows and AI Agents](https://dev.to/__e712cbcbfb/how-to-add-human-in-the-loop-approval-to-n8n-workflows-and-ai-agents-4cg8)
