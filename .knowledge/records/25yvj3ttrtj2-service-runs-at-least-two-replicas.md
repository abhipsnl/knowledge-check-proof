---
knowledge: 1
id: '25yvj3ttrtj2'
kind: 'decision'
title: 'The service runs at least two replicas'
checks:
  - config_key: 'config/service.yaml#replicas'
    must: '>= 2'
---
With one replica, every deploy and every node restart takes the service down. Two is the smallest count that keeps
it serving through a rolling deploy.
