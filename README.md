# AMI SA COFFEE price snapshot

This repository contains only the public JSON snapshot consumed by the AMI SA COFFEE API fallback.

- It contains no application source code.
- It contains no credentials or private tokens.
- `fetchedAt`, `sourceUpdatedAt`, per-group age and status are included in the JSON.
- A stale snapshot may still be shown as the latest confirmed price, but it must never be labeled realtime.

The snapshot is published for read-only HTTPS access by the Vercel API.
