# OpenClaw Profile Export (Sanitized)

This repo stores non-secret OpenClaw setup info:
- openclaw.json (sanitized)
- openclaw-gateway.service (if present)
- status-deep.txt
- doctor.txt

Restore notes:
1) Install OpenClaw
2) Copy config fields manually from openclaw.json
3) Re-add secrets locally (API keys, tokens) via env/configure
4) restart: openclaw gateway restart
