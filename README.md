# High-Availability Cloud API Gateway, Load Balancer & Caching Architecture

[![Docker Compose & Nginx Config CI](https://github.com)](https://github.com)

A resilient, containerized **API Gateway, Load Balancing, Rate Limiting (DDoS Protection), and Distributed Caching** architecture built with **Docker Compose, Nginx, and Redis**.

## System Architecture

```text
[External Client / Traffic]
       |
       v (Port 8080 - Single Public Entrypoint)
+--------------------------------------------------------------+
|  Nginx Reverse Proxy & API Gateway (nginx:alpine)            |
|  * Round-Robin Load Balancing across backend replicas        |
|  * Token-Bucket Rate Limiting (2 req/s, burst=3 -> HTTP 429) |
+------------------------------+-------------------------------+
                               | (Isolated Bridge Network)
               +---------------+---------------+
               v               v               v
      +----------------+ +----------------+ +----------------+
      | Backend Node 1 | | Backend Node 2 | | Redis Cache    |
      | (Replica 1)    | | (Replica 2)    | | (64MB LRU RAM) |
      +----------------+ +----------------+ +----------------+
```

## Key Cloud & SRE Capabilities

* **Zero-Downtime Load Balancing & Failover:** Distributes traffic evenly across multiple backend container replicas (`api-1`, `api-2`). Automatically routes around failed nodes without client-facing downtime.
* **Edge Rate Limiting (DDoS Mitigation):** Enforces strict request throttling (`2r/s` per client IP) at the gateway layer, returning `HTTP 429 Too Many Requests` against traffic spikes.
* **Network Isolation:** Backend nodes and the Redis in-memory store run inside a private Docker bridge network (`private-cloud-net`) with zero direct external port exposure.
* **In-Memory Caching Layer:** Configures `redis:alpine` with a `64MB` memory cap and `allkeys-lru` eviction policy for sub-millisecond data retrieval.
* **Automated CI Pipeline:** GitHub Actions spins up the multi-container stack on every commit to verify `docker compose` syntax and live HTTP health.

## Quick Start & Verification

```bash
# 1. Start the multi-container architecture
docker compose up -d

# 2. Test Round-Robin Load Balancing
curl -i http://localhost:8080

# 3. Tear down resources
docker compose down
```
