# IPTV Health Monitor

![Version](https://img.shields.io/badge/version-1.2.0-blue)
![Tests](https://img.shields.io/badge/unit%20tests-32%2F32-brightgreen)
![Platform](https://img.shields.io/badge/platform-TrueNAS%20SCALE-blue)
![Language](https://img.shields.io/badge/language-Python-yellow)
![Recovery](https://img.shields.io/badge/recovery-dry%20run-orange)

## Overview

IPTV Health Monitor is a lightweight infrastructure monitoring
and intelligent recovery framework designed for Jellyfin and
Dispatcharr running on TrueNAS SCALE.

The project was developed to investigate IPTV playback instability,
abnormal FFprobe resource consumption, and container-level
out-of-memory (OOM) events.

It has since evolved into a modular monitoring framework featuring
automated diagnostics, persistent metrics, Discord notifications,
playback-aware recovery safeguards, and dashboard integration.

## Project Objectives

- Improve IPTV infrastructure reliability.
- Detect abnormal process and container resource consumption.
- Identify and report out-of-memory events.
- Reduce manual troubleshooting through automation.
- Protect active media playback from disruptive recovery actions.
- Provide centralized infrastructure visibility.
- Validate recovery decisions before enabling automated remediation.

## Features

### Infrastructure Monitoring

- Automated monitoring at 60-second intervals.
- Container availability and health checks.
- Container memory utilization.
- Host available memory monitoring.
- FFmpeg and FFprobe process tracking.
- Process runtime and resident memory analysis.
- Container OOM event detection.
- Transcoding cache and filesystem monitoring.
- Persistent historical metrics.
- Automated log retention.

### Intelligent Recovery Engine

- Persistent tracking of suspicious FFprobe processes.
- Consecutive critical sample confirmation.
- Process identity and container membership verification.
- Linux process start-time verification.
- Host boot ID verification.
- PID reuse protection.
- Per-process recovery cooldowns.
- Global recovery attempt limits.
- Dry-run recovery simulation.

### Recovery Safety Controls

The recovery engine evaluates multiple safeguards before
proposing a recovery action.

| Safety control | Behavior |
|---|---|
| Active media playback | Block recovery |
| Recording timers present | Block recovery |
| API telemetry unavailable | Block recovery |
| Process identity mismatch | Block recovery |
| Missing monitoring samples | Reset confirmation |
| Recovery cooldown active | Block recovery |
| Global attempt limit reached | Block recovery |

**Actual automated process termination is not implemented
in V1.2.0. All recovery actions are simulated.**

### Discord Integration

- Warning and critical health notifications.
- OOM event notifications.
- Alert escalation.
- Notification cooldowns.
- Delivery retries.
- Recovery decision notifications.
- Duplicate notification suppression.
- Incident clearance notifications.

### Dashboard Integration

A lightweight HTTP API provides sanitized monitoring metrics
for external dashboard and availability monitoring services.

Supported integrations:

- Homepage
- Uptime Kuma
- Discord

API endpoints:

| Endpoint | Purpose |
|---|---|
| `/status` | Infrastructure metrics in JSON format |
| `/health` | Infrastructure health and availability |

## Architecture

```mermaid
flowchart TD
    Provider[IPTV Provider] --> Dispatcharr
    Dispatcharr --> Jellyfin
    Jellyfin --> Clients[Media Clients]

    Dispatcharr -. Diagnostics .-> Monitor
    Jellyfin -. Diagnostics .-> Monitor

    Cron[Cron Scheduler] --> Monitor[IPTV Health Monitor]

    Monitor --> Recovery[Intelligent Recovery Engine]
    Recovery --> Safety[Playback and Process Safety Checks]
    Safety --> Simulation[Dry-Run Recovery Decision]

    Monitor --> Metrics[Persistent Metrics and State]
    Monitor --> Discord[Discord Notifications]

    Metrics --> API[Lightweight HTTP API]
    API --> Homepage
    API --> Kuma[Uptime Kuma]
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3 | Monitoring and recovery logic |
| Bash | Execution and service management |
| TrueNAS SCALE | Infrastructure platform |
| Docker | Containerized applications |
| Linux procfs | Process identity and resource metrics |
| Linux cgroups | Container resource monitoring |
| REST APIs | Jellyfin integration |
| systemd | Dashboard API service management |
| Cron | Scheduled execution |
| JSON | Persistent metrics and state |
| Discord Webhooks | Notifications |
| Homepage | Infrastructure visualization |
| Uptime Kuma | Availability monitoring |
| Python unittest.mock | Isolated automated testing |

## Development Environment

The project was developed and tested in a personal homelab.

| Component | Specification |
|---|---|
| Server | Lenovo ThinkCentre M900 |
| Processor | Intel Core i7-6700 |
| Memory | 16 GB DDR4 |
| Graphics | Intel HD Graphics 530 |
| Operating System | TrueNAS SCALE |
| Media Server | Jellyfin |
| IPTV Management | Dispatcharr |

## Testing and Validation

V1.2.0 has completed 32 isolated automated unit tests.

| Test suite | Result |
|---|---|
| Recovery engine | 21/21 passed |
| Recovery notifications | 11/11 passed |
| Total | 32/32 passed |

Additional functional validation includes:

- Live Jellyfin API authentication.
- Active playback detection.
- Recording timer retrieval.
- Live Linux process identity inspection.
- Discord webhook delivery.
- Automatic scheduled execution.
- Homepage dashboard integration.

Extended dry-run observation is ongoing.

Synthetic tests validate decision logic but do not establish
the safety of actual automated process termination.

## Preliminary Performance Observations

During an approximately three-hour monitoring period:

- 175 monitoring samples reported healthy status.
- No new Jellyfin OOM kills were detected.
- No critical recovery candidates were detected.
- Jellyfin memory usage remained approximately 10%.
- Dispatcharr memory usage remained approximately 17-19%.
- Host available memory remained above 8 GiB.

These observations represent a specific tested workload
and are not a guarantee of performance across all streams
or environments.

## Screenshots

Dashboard screenshots and notification examples will be
added as part of the public release documentation.

## Security

The project follows a conservative recovery design.

- Recovery is disabled when required telemetry is unavailable.
- API credentials are stored separately from source code.
- Dashboard exports exclude authentication credentials.
- Process identity is checked before simulated recovery.
- Active playback and recording timers block recovery.
- Automatic container restarts are not implemented.
- Automatic transcoding cache deletion is not implemented.

Environment-specific configurations, credentials, subscription
URLs, and private infrastructure details are excluded from
this public repository.

## Installation

Public installation instructions and sanitized configuration
templates are currently being prepared.

The original implementation is operational in a personal
TrueNAS homelab.

## Development Roadmap

- [x] Automated infrastructure monitoring
- [x] Persistent historical metrics
- [x] Discord health notifications
- [x] Homepage dashboard integration
- [x] Uptime Kuma integration
- [x] Jellyfin API safety integration
- [x] Process identity verification
- [x] Persistent dry-run recovery engine
- [x] Recovery engine unit testing
- [x] Recovery-specific Discord notifications
- [x] Recovery notification unit testing
- [x] Homepage recovery metrics
- [ ] Extended dry-run validation
- [ ] Portable configuration templates
- [ ] Public source code documentation
- [ ] Optional active recovery evaluation

## Skills Demonstrated

This project demonstrates practical experience in:

- Linux systems administration
- Infrastructure monitoring and observability
- Python automation
- Container administration
- API integration
- Resource and performance analysis
- Incident detection and troubleshooting
- Defensive software design
- Automated software testing
- Technical documentation

## Disclaimer

This project is an independent homelab implementation and
is not affiliated with Jellyfin, Dispatcharr, or TrueNAS.

It is intended for educational and infrastructure monitoring
purposes. Users are responsible for ensuring their media
sources are authorized.

## License

MIT License.
