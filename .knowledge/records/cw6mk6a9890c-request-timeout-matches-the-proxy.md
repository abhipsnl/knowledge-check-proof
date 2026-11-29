---
knowledge: 1
id: 'cw6mk6a9890c'
kind: 'fact'
title: 'The request timeout matches the proxy idle timeout'
checks:
  - config_key: 'config/service.yaml#timeout_seconds'
    assumes: '== 30'
---
The proxy in front of the service closes idle connections after 30 seconds. A longer timeout here would let the proxy
cut a request the service still thinks is running.
