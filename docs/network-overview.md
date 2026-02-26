# Network Overview

## Project Summary
Home lab built for hands-on network engineering practice and self-hosted services.
Running on a Raspberry Pi 5 server with a TP-Link managed switch, patch panel, and server rack.

## Goals
- Learn network engineering fundamentals (VLANs, subnets, DNS, monitoring)
- Self-host services using Docker on the Pi 5
- Build observable, documented infrastructure

## Hardware Inventory
| Device | Model | Role | Location |
|---|---|---|---|
| Server | Raspberry Pi 5 | Docker host, all services | Server rack |
| Switch | TP-Link TL-SG1218MPE (18-port, 16x POE+) | Core network switch | Server rack |
| Patch Panel | 24-port | Cable management | Server rack |

## Software Stack
| Service | Purpose | Stack |
|---|---|---|
| Pi-hole | DNS + network-wide ad/tracker blocking | Docker |
| Portainer | Docker container management UI | Docker |
| Uptime Kuma | Service + host uptime monitoring | Docker |
| Prometheus | Metrics collection and storage | Docker |
| Grafana | Metrics dashboards | Docker |
| Node Exporter | Pi hardware metrics (CPU, RAM, temp, disk) | Docker |
| SNMP Exporter | TP-Link switch metrics (per-port bandwidth, errors) | Docker |
| Tailscale | Secure remote access VPN | Native |

## Status
🚧 In progress — Pi 5 initial setup
