# 🎯 MITRE ATT&CK Detection Coverage for Wazuh SIEM

Systematic Detection Engineering project: assess current detection coverage,
identify gaps, and engineer custom Wazuh detection rules mapped to MITRE ATT&CK.

## 📋 Project Overview

Most SOC teams deploy a SIEM and stop there. This project answers a different question:
**"Which attacker techniques can we actually detect — and which ones slip through silently?"**

Methodology:
1. **Assess** — map current detection coverage (from my previous labs)
2. **Prioritize** — select high-prevalence techniques detectable via Windows telemetry
3. **Engineer** — write custom Wazuh detection rules
4. **Validate** — test each rule with Atomic Red Team / native Windows tools
5. **Document** — record evidence, findings and lessons learned

## 🏗️ Lab Environment

| Role | System |
|------|--------|
| SIEM | Wazuh Manager (Amazon Linux 2023) |
| Endpoint | Windows 10/11 + Wazuh Agent + Sysmon |
| Attacker | Kali Linux / Atomic Red Team |

## 📊 Coverage Status

| Status | Count | Notes |
|--------|-------|-------|
| ✅ Detected (previous labs) | 5 | T1558.003, T1550.002, T1046, T1110.001, T1087.002 |
| ✅ Validated (this project) | 8 | T1070.001, T1059.001, T1053.005, T1547.001, T1003.001, T1021.002, T1078.003, T1027.002 |
| 🎯 Planned | 2 | T1055.001, T1059.003 — engineered, lab-blocked |
| ⚠️ Engineered (rule 100021, precursor-based) | 1 | T1003.006 — DCSync (4662 telemetry gap) |
| 🛡 Mitigated (attempted) | 2 | T1558.001, T1558.002 — blocked by DC PAC enforcement |
| ✅ Validated (AI / ATLAS) | 1 | ATLAS AML.T0051 — LLM prompt injection / tool abuse (custom app) |

## 🗺️ Technique Roadmap

| ID | Technique | Status |
|----|-----------|--------|
| T1070.001 | Indicator Removal: Clear Windows Event Logs | ✅ Done |
| T1059.001 | Command & Scripting: PowerShell | ✅ Done |
| T1053.005 | Scheduled Task | ✅ Done |
| T1547.001 | Registry Run Keys | ✅ Done |
| T1003.001 | LSASS Memory | ✅ Done |
| T1021.002 | SMB/Windows Admin Shares | ✅ Done |
| T1078.003 | Valid Accounts: Local Accounts | ✅ Done |
| T1027.002 | Software Packing | ✅ Done |
| T1059.003 | Windows Script Host | 🎯 Engineered (rule 101001), lab-blocked |
| T1055.001 | Process Injection: DLL Injection | 🎯 Engineered (rule 100802), lab-blocked |
| T1003.006 | OS Credential Dumping: DCSync | ⚠️ Engineered (rule 100021, precursor-based) |
| T1558.001 | Steal or Forge Kerberos Tickets: Golden Ticket | 🛡 Attempted, mitigated (PAC enforcement) |
| T1558.002 | Steal or Forge Kerberos Tickets: Silver Ticket | 🛡 Attempted, mitigated |
| ATLAS AML.T0051 | LLM Prompt Injection / Tool Abuse (custom app) | ✅ Validated (atlas/) |

## 📁 Structure

- `rules/` — custom Wazuh detection rules (XML), grouped by tactic
- `documentation/` — per-technique analysis & test results
- `screenshots/` — alert evidence from Wazuh Dashboard
- `attack-navigator-layers/` — ATT&CK Navigator coverage map (JSON)
- `sigma/` — vendor-agnostic Sigma twins (9 rules)
- `docs/` — interactive coverage explorer + case-study landing (GitHub Pages)
- `atlas/` — vulnerable LLM assistant app + lab notes (ATLAS case)

## 🚀 How to deploy these rules

To use these detection rules in your own Wazuh environment:

**Step 1:** Copy the XML files from the `rules/` directory to the rules folder on your Wazuh Manager:

    sudo cp rules/*/*.xml /var/ossec/etc/rules/

**Step 2:** Ensure the rules are included in your Wazuh configuration. If you are using a custom file (e.g., `mitre_coverage.xml`), add the following to `/var/ossec/etc/ossec.conf` inside the `<ruleset>` block:

    <rule_dir>/var/ossec/etc/rules/</rule_dir>

**Step 3:** Validate the XML syntax before restarting to avoid manager crashes:

    sudo /var/ossec/bin/wazuh-logtest

**Step 4:** Restart the Wazuh Manager to apply the new rules:

    sudo systemctl restart wazuh-manager
    sudo systemctl status wazuh-manager

## 🗺️ Coverage matrix

![Coverage matrix](screenshots/coverage_matrix.png)

- **Case-study landing:** assem8ler.github.io/mitre-attack-detection-coverage/
- **Live interactive map:** [assem8ler.github.io/mitre-attack-detection-coverage/coverage-explorer.html](https://assem8ler.github.io/mitre-attack-detection-coverage/coverage-explorer.html)
- **Navigator layer:** [`attack-navigator-layers/coverage.json`](attack-navigator-layers/coverage.json) — open in [ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/)
- **Explorer source:** [`docs/coverage-explorer.html`](docs/coverage-explorer.html)

Legend: dark green = custom Wazuh rule validated with attack + benign tests in this project · light green = detected in the AD purple team lab · grey = planned.

## 🧾 Portable detections (Sigma)

Every validated technique also ships as a vendor-agnostic [Sigma](https://github.com/SigmaHQ/sigma) rule in [`sigma/`](sigma/), so the detections travel beyond Wazuh:

| Sigma rule | Technique | Wazuh twin |
|---|---|---|
| [`win_security_clear_windows_event_logs.yml`](sigma/win_security_clear_windows_event_logs.yml) | T1070.001 | 100101 / 100102 |
| [`win_powershell_suspicious_scriptblock.yml`](sigma/win_powershell_suspicious_scriptblock.yml) | T1059.001 | 100201 / 100202 |
| [`win_scheduled_task_creation_suspicious.yml`](sigma/win_scheduled_task_creation_suspicious.yml) | T1053.005 | 100301 → 100302 |
| [`win_registry_run_key_write.yml`](sigma/win_registry_run_key_write.yml) | T1547.001 | 100401 |
| [`win_lsass_memory_comsvcs_dump.yml`](sigma/win_lsass_memory_comsvcs_dump.yml) | T1003.001 | 100501 |
| [`win_admin_share_remote_access.yml`](sigma/win_admin_share_remote_access.yml) | T1021.002 | 100601 |
| [`win_local_account_admin_add.yml`](sigma/win_local_account_admin_add.yml) | T1078.003 | 100701 / 100702 |
| [`win_software_packing_arguments.yml`](sigma/win_software_packing_arguments.yml) | T1027.002 | 100901 |
| [`win_kerberoasting_tgs_request.yml`](sigma/win_kerberoasting_tgs_request.yml)  | T1558.003 | 100012 |
| [`win_dcsync_directory_service_access.yml`](sigma/win_dcsync_directory_service_access.yml) | T1003.006 | — |
| [`llm_prompt_injection_tool_abuse.yml`](sigma/llm_prompt_injection_tool_abuse.yml) | ATLAS AML.T0051 (+T1552.001 / T1005) | 100040 / 100041 / 100042 |

## 🧠 Lessons learned

- **Telemetry before rules**: Rules 100701/100702 were syntactically valid but silent until Account Management audit was enabled via secpol.msc (User Account Management + Security Group Management → Success).
- **Decoder mismatch**: Wazuh 4.14.7 decodes Windows EventChannel as `windows_eventchannel`, not `json` (logtest with raw JSON showed `json` decoder, misleading debugging).
- **Parent rule IDs**: Event 4720 chains to rule 60109, event 4732 to 60154/60170 (not 60106 which is for 4728 group member removal).
- **Timezone awareness**: VM clock (Moscow UTC+3) vs host clock (Vladivostok UTC+10) caused confusion about event freshness; always check UTC timestamps in alerts.json.
- **Sysmon include/exclude semantics**: empty `onmatch="include"` logs nothing; empty `onmatch="exclude"` logs everything.
- **PowerShell 5.1 pitfalls**: no `[uint]` accelerator (use `[uint32]`); `>` redirection writes UTF-16 and breaks `[xml]` casts.
- **SSH paste corruption**: multi-line heredoc pastes can mangle rule files; deploy rules with single-line `printf`.
- **EventChannel forwarding gap**: the Wazuh agent in this lab did not forward injector-generated Sysmon 8/10 (archives.json evidence, interactive + SYSTEM contexts), blocking T1055.001 validation.
- **Interactive-process alerting gap**: beyond Sysmon 8/10, cscript/wscript Sysmon-1 and Security 4688 for interactive sessions also produce no manager alerts; only cmd/conhost Sysmon-1 and service-context events alert reliably.
- **auditpol localization (Russian Windows):** Subcategory names are localized; use GUIDs (`{0CCE923B-...}`) for reliable configuration across locales.
- **SACL on AD:\ drive:** `Get-Acl`/`Set-Acl` do not persist SACL changes on the AD: PSDrive; use `dsa.msc` GUI or `DirectoryEntry` with raw security descriptor.
- **Noise vs signal in 4662:** Default audit generates heavy noise (Read property 0x10 from computer accounts); filter by AccessMask 0x100 + non-computer subject for DCSync signal.
- **Kerberos forgery on hardened DC:** patched Server 2022 rejects naive impacket golden/silver tickets (PAC enforcement, CVE-2022-37967); document as mitigation-validation, not failure.
- **Kerberos clock skew:** verify date -u on attacker and DC (<5 min); Kali 2026 lacks ntpdate (use ntpsec-ntpdate or manual set).
- **Wazuh json fields:** for log_format json, rule fields use bare names (tool, input), not json.* prefix.
- **One alert per event:** highest-level matched rule wins; lower rules cover partial events.
- **Wazuh 4.x rules autoload:** /var/ossec/etc/rules/*.xml loaded automatically; <include> breaks analysisd.
- **Host VPN vs VM NAT:** Happ on host blocked VM internet/enrollment; disable during lab downloads.

## ⚠️ Disclaimer

All testing is performed in an isolated home lab environment for educational purposes.

## 🔗 Related Projects

- [Active Directory Purple Team Lab](https://github.com/Assem8ler/active-directory-purple-team-lab)
- [Wazuh SIEM Fundamentals](https://github.com/Assem8ler/wazuh-siem-fundamentals)
