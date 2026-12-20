# Lab Notes

## Environment
- Platform: TryHackMe – Exploring Wazuh
- Wazuh version observed: `4.14.3`
- Access method: browser-based hosted lab
- Local machine: Mac; no local Wazuh deployment

## Session 1 – Dashboard access and inventory

### Actions performed
1. Started the TryHackMe lab machine.
2. Opened the lab-provided Wazuh dashboard URL.
3. Reached the Wazuh Overview page.
4. Inspected the registered Ubuntu and Windows agents.

### Observations
- Registered agents: 2
- Active agents: 0
- Disconnected agents: 2
- Ubuntu endpoint: `linux-server`, ID `003`
- Windows endpoint: `WIN-SERVER`, ID `002`

### Interpretation
The agents were registered in Wazuh but displayed as disconnected during this observation. This indicates that the manager was not currently receiving their agent telemetry. It does not, by itself, establish malicious activity.

## Session 2 – Agent connectivity investigation

Complete after performing the relevant room exercise.

- Date/time:
- Task or exercise:
- What I checked:
- Result shown by Wazuh:
- Explanation:
- Screenshot filename:

## Session 3 – File Integrity Monitoring

Complete after performing the FIM exercise.

- Monitored path:
- Test file or change performed:
- Event/action detected:
- Timestamp:
- Rule / alert details:
- Analyst interpretation:
- Screenshot filename:

## Session 4 – Vulnerability and alert review

Complete after performing the relevant exercise.

- Endpoint:
- Vulnerability or alert reviewed:
- Severity:
- Evidence / details:
- Analyst interpretation:
- Recommended follow-up:
- Screenshot filename:
