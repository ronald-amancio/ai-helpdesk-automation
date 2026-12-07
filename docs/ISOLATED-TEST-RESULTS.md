# V3 isolated logic test results — 2026-12-07

**Scope:** Tests executed against JavaScript extracted directly from the V3 n8n workflow on the feature branch. The code was run in an isolated JavaScript environment with mocked n8n `$input` and `$('Enquiry')` values. **These are not live n8n execution tests.**

| Scenario | Result |
| --- | --- |
| Valid website enquiry | PASS |
| Invalid email rejected | PASS |
| Missing consent rejected | PASS |
| Short message rejected | PASS |
| Spreadsheet formula-like subject accepted by validator (must be escaped before Sheets) | PASS |
| Sensitive billing enquiry routed to manual review status | PASS |
| Low confidence routed to manual review status | PASS |
| Malformed AI JSON routed to manual review status | PASS |
| High-confidence ordinary enquiry marked draft ready for human review | PASS |

**9 of 9 isolated tests passed.**

## Important release blockers
- Gmail draft creation is still a placeholder and must be implemented and live-tested.
- Google Sheets append, Groq calls, Gmail triggers, and webhook responses have **not** been tested in n8n.
- Error branch currently ends at a placeholder; implement real alerts, retry/recovery and persistence.
- Static form must be updated to submit consent and must be protected by a server-side gateway.
- Google Sheets formula escape expression and node schema compatibility need live verification.
- Validate Gmail-specific branch handling, confidentiality controls, and n8n version compatibility.
- A webhook should return a success response only after durable persistence, and Gmail errors should not attempt webhook responses.
- Never use this candidate with real customer data until all release gates pass.
