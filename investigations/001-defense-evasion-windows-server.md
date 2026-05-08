# Investigation #001 — Defense Evasion Detection

**Date:** 2026-05-08  
**Analyst:** Rushna Meraj  
**System:** Windows-Server-2019  
**SIEM:** Wazuh 4.7.5  
**Severity:** Low  

## Summary
Wazuh SIEM detected Defense Evasion activity on Windows Server 2019
immediately after agent deployment. Technique identified was
T1562 - Impair Defenses (Disable or Modify Tools).

## Timeline
- 18:00 UTC — Wazuh agent connected to manager
- 18:05 UTC — First alert fired: Defense Evasion tactic detected
- 18:05 UTC — Rule level 3 alert confirmed in dashboard

## MITRE ATT&CK Mapping
- Tactic: Defense Evasion (TA0005)
- Technique: T1562 — Impair Defenses: Disable or Modify Tools

## Findings
Rule level 3 alert indicating baseline system activity consistent
with Windows security tool modification detected on freshly deployed
Windows Server 2019. No malicious actor confirmed at this stage.

## Evidence
- Wazuh MITRE ATT&CK dashboard showing Defense Evasion tactic
- <img width="2544" height="1392" alt="image" src="https://github.com/user-attachments/assets/c12f8d8c-0a08-48a7-ba06-35bad1885050" />
- Alert timeline showing activity at 18:00 UTC
- Rule level 3 triggered on agent ID 001

## Action Taken
- Alert triaged as low severity
- Logged for baseline documentation
- System flagged for continued monitoring
- No containment required at this stage

## Verdict
True Positive — Baseline activity consistent with Windows
default behaviour. No immediate threat. Continue monitoring.

## Lessons Learned
Newly deployed Windows Server agents commonly trigger Defense
Evasion alerts during initial configuration. Establishing a
baseline period of 24-48 hours is recommended before treating
these alerts as actionable.
