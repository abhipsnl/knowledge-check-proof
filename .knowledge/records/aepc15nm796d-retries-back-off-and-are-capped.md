---
knowledge: 1
id: 'aepc15nm796d'
kind: 'decision'
title: 'Retry waits double each attempt and are capped at MAX_DELAY_SECONDS'
checks:
  - code: 'src/retry.py'
    text: 'delay = min(BASE_DELAY_SECONDS * (2 ** attempt), MAX_DELAY_SECONDS)'
    must: 'exist'
---
Without the cap, a long outage leaves each client waiting minutes between attempts, so recovery lags well behind the
dependency coming back. The cap keeps the longest single wait at 30 seconds.
