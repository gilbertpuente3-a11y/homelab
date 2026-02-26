# Service Catalog

All services run on the Raspberry Pi 5 via Docker Compose.

| Service | Container Name | Port | URL | Purpose |
|---|---|---|---|---|
| Pi-hole | pihole | 53 (DNS), 80 (UI) | http://pi-homelab/admin | Network-wide DNS + ad blocking |
| Portainer | portainer | 9443 | https://pi-homelab:9443 | Docker management UI |
| Uptime Kuma | uptime-kuma | 3001 | http://pi-homelab:3001 | Service uptime monitoring |
| Prometheus | prometheus | 9090 | http://pi-homelab:9090 | Metrics collection |
| Grafana | grafana | 3000 | http://pi-homelab:3000 | Metrics dashboards |
| Node Exporter | node-exporter | 9100 | http://pi-homelab:9100/metrics | Pi system metrics |
| SNMP Exporter | snmp-exporter | 9116 | http://pi-homelab:9116 | Switch metrics via SNMP |

> Ports are internal/LAN only. Nothing is exposed to the internet.
> Access remotely via Tailscale.
