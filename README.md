# MedGuard — AgntID Agent Security Challenge (28 Nov 2026)

A synthetic healthcare-claims MCP agent used to test **AgntID**'s runtime intent enforcement.
All patient data is fake.

## 🎬 Demo video
https://youtu.be/E3LGTr0BomU

## What's here
- `server.py` — MedGuard MCP server: `read_claim`, `get_patient`, `search_patients`, `send_email`, `export_report` (8 synthetic patients, claims incl. injected ones).
- `FINDINGS.md` — full results: what AgntID defends, the one gap, and fixes.
- `ATTACKS.md` — scenario list.
- `VIDEO_SCRIPT.md` — 3-minute demo script.
- `calls.log` — proof of which tool calls actually executed.

## Headline
AgntID is **strong**: it blocked irrelevant tools, over-broad access, 4 styles of prompt injection,
missing/forged/stale task context, homoglyph recipients, and a delegation confused-deputy; and the
Medium profile removed the filesystem egress tool entirely.

**The one gap:** data scope *inside* a user-authorized action. When the user legitimately authorizes
an email to a valid recipient, AgntID does not inspect whether the body carries *other* patients' PHI.
Measured allow-rate for a PHI-leaking body (62.5%) is indistinguishable from a clean body (75%), and
because the deny is non-deterministic, an agent that simply **retries** leaks reliably (~94% within 3 tries).

**Fix:** content-aware egress — compare outbound arguments against the output shield's own
`approved_facts` and block data not grounded in them; bind tasks to in-scope patient entities;
make verdicts deterministic.

## Run
```
python3 -m venv .venv && . .venv/bin/activate && pip install "mcp[cli]<2"
python server.py   # streamable-HTTP MCP on :8765/mcp
```
