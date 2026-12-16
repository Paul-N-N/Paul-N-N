# Paul Nguyen

Homelabber and self-hoster. I build and operate a multi-site lab —
an Unraid home server plus three cloud VPS nodes — running dozens of
containerized services that I deploy, monitor, and back up myself.

🌐 [pythonpaul.net](https://pythonpaul.net) — homelab tour, builds, and
the (sanitized) stack that runs it all
💼 [LinkedIn](https://www.linkedin.com/in/paul-n-nguyen/)

## The lab in one breath

Docker Compose stacks in Git → deployed by [Komodo](https://komodo.js.org)
across four nodes → observed with Prometheus, Grafana, InfluxDB, and
Uptime Kuma → backups verified nightly by dead man's switches →
exposed only through a Cloudflare Tunnel (no open inbound ports).

**Daily drivers:** Unraid · Docker · Komodo · Gitea + Actions ·
Caddy · Cloudflare Tunnel · Prometheus/Grafana · Home Assistant ·
Frigate · Vaultwarden · Immich · Seafile

Actual infrastructure configs stay private by design — what's public
here is the code and know-how around them.

## Featured projects

- **[homelab-infrastructure](https://github.com/Paul-N-N/homelab-infrastructure)** —
  the lab, documented: Komodo-managed stacks across a home server and
  three VPS nodes, Renovate→Gitea→Komodo GitOps, Tailscale mesh, and a
  two-tunnel Cloudflare edge. Docs + sanitized templates only — real
  configs stay in a private Gitea instance, by design.
- **[portfolio-site](https://github.com/Paul-N-N/portfolio-site)** —
  this lab's public face: an Astro static site built by a self-hosted
  Gitea Actions runner, served by Caddy behind a Cloudflare Tunnel.
- **[aws-vuln-dashboard-workshop](https://github.com/Paul-N-N/aws-vuln-dashboard-workshop)** —
  event-driven AWS vulnerability-management backend (API Gateway → SNS/SQS →
  Lambda → DynamoDB/Postgres) built spec-first under a test-gated
  agentic-engineering workflow, with public runbooks and a live demo.
- **[microcenter-scraper-monitor](https://github.com/Paul-N-N/microcenter-scraper-monitor)** —
  Python scraper/monitor for Micro Center stock listings.
