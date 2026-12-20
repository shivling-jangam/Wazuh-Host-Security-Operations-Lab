# Endpoint Inventory Report

## Scope
Initial inventory review of the two endpoints registered in the hosted Wazuh lab.

## Observed assets

| Agent ID | Hostname | IP address | Operating system | Group | Cluster node | Version | Status |
|---|---|---|---|---|---|---|---|
| `003` | `linux-server` | `10.82.116.88` | Ubuntu 24.04.1 LTS | `default` | `node01` | `4.14.3` | Disconnected |
| `002` | `WIN-SERVER` | `10.82.99.206` | Windows Server 2019 Datacenter 10.0.17763.1821 | `default` | `node01` | `4.14.3` | Disconnected |

## Summary
- Total registered endpoints: 2
- Active at time of review: 0
- Disconnected at time of review: 2

## Analyst assessment
Both endpoints were registered but disconnected at the time of observation. This is an availability / telemetry coverage concern. The status alone is not evidence of compromise.

## Recommended validation
1. Confirm whether the lab endpoint machines are running.
2. Follow the room's agent connectivity instructions.
3. Recheck agent status in Wazuh.
4. Record whether either endpoint becomes active and whether telemetry is received.

## Evidence
Add screenshot filenames and capture dates here:
- Overview:
- Agent list:
- Ubuntu details:
- Windows details:
