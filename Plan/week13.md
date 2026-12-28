# Week 13: Deployment and operations

**Exit check:** Running over HTTPS with metrics, alerts and a tested restore.

## Day 1: Images
- **Build:** Multi-stage, non-root Dockerfiles; separate migration step.
- **How:** `deploy/compose.prod.yml`.
- **Test:** Run locally.
- **Done when:** Starts clean.

## Day 2: NGINX and Redis
- **Build:** Proxy web, API, WebSocket; two API instances.
- **How:** Shared rate limits in Redis; strict local login limit if Redis is down. Trust forwarded IPs only from NGINX.
- **Test:** Stop Redis.
- **Done when:** Mail keeps working.

## Day 3: Server
- **Build:** VM, firewall, SSH keys, Let's Encrypt.
- **How:** Expose 80 and 443 only; secrets outside Git; demo mode off.
- **Test:** Port scan.
- **Done when:** HTTPS works.

## Day 4: CI/CD
- **Build:** Build, push to GHCR, deploy after tests.
- **How:** Document rollback.
- **Test:** Roll back once.
- **Done when:** Repeatable.

## Day 5: Metrics
- **Build:** Prometheus and Grafana.
- **How:** Latency, errors, queue age, outbox lag, dead count, disk; alerts; keep private.
- **Test:** Inject a fault.
- **Done when:** Alert fires.

## Day 6: Backups
- **Build:** `pg_dump` and object copies off the server.
- **How:** Restore into an empty environment.
- **Test:** Verify data.
- **Done when:** Restore time and loss window recorded.

## Day 7: Runbooks
- **Build:** Deploy, rollback, restore, rotate secrets.
- **How:** Write exact commands.
- **Test:** Follow one.
- **Done when:** Works.
