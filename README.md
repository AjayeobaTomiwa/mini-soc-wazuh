# Mini SOC with Wazuh, Suricata and Sysmon

A small security operations lab built in VMware. Suricata watches the network, Sysmon watches a Windows 11 endpoint, and both feed one Wazuh dashboard. I attacked it from a Kali machine and checked what got caught.

Built with my classmate Chris for COMP-1285 (Introduction to Security Operations) at RRC Polytech, December 2026. The bank in the project scenario is fictional.

## The lab

| Machine | Job | IP |
|---|---|---|
| Ubuntu Server | Wazuh manager and dashboard | 192.168.221.10 |
| Windows 11 | Sysmon, Wazuh agent, file monitoring | 192.168.221.11 |
| Ubuntu Desktop | Suricata, Wazuh agent, file monitoring | 192.168.221.24 |
| Kali Linux | Attacker | 192.168.221.25 |
| pfSense | Gateway and firewall | 192.168.221.1 |

```mermaid
flowchart LR
    K[Kali] -->|test attacks| U[Ubuntu Desktop<br/>Suricata + agent]
    U -->|alerts, file changes| W[Wazuh manager<br/>+ dashboard]
    S[Windows 11<br/>Sysmon + agent] -->|process events, file changes| W
```

## What was tested

| Test | How | Result |
|---|---|---|
| Ping | `ping` from Kali | Caught by Suricata, shown in Wazuh |
| Port scan | `nmap -sS -p 1-50` | Caught in the Suricata log |
| SSH password guessing | `hydra` | Caught in the Suricata log |
| `.exe` download over HTTP | `curl` | Caught in the Suricata log |
| New Windows user | `net user testuser /add` | Sysmon event with the full command line in Wazuh |
| New file on Ubuntu | Created in Documents | Shown in Wazuh as "File added to the system" |
| New file on Windows | Created in Documents | Intermittent |
| Automatic blocking | Wazuh `firewall-drop` | **Did not work, see below** |

![Suricata ping alert opened in the Wazuh dashboard](screenshots/wazuh-suricata-icmp-event.png)

The screenshot below is from a repeat run using the name `testuser2`.

![Sysmon event in Wazuh showing the net user command](screenshots/wazuh-sysmon-net-user-event.png)

More evidence is in [`screenshots`](screenshots).

## What went wrong, and why

**Automatic blocking hit the wrong machine.** The rule was meant to block Kali on the Ubuntu machine. It was set to agent `002`, but the dashboard shows Ubuntu was agent `003` and `002` was Windows. The Ubuntu [response log](screenshots/active-response-check.png) has only agent restarts, and Kali's address never showed up in the firewall. The [config here](wazuh/manager-active-response.xml) has the corrected ID, but I haven't re-tested it.

It also triggers on Wazuh rule `86601`, which covers Suricata alerts in general, so a harmless ping would get a machine blocked. A real setup should trigger on specific high-confidence alerts.

**Windows file monitoring was unreliable.** Scans ran every 300 seconds. Real-time monitoring is the next thing to try.

**The Suricata rules are noisy.** They're a starting point:

- The scan rule fires on every new TCP connection. It needs a threshold.
- The SSH rule matches any SSH session, not just failed logins.
- The ping rule also fires on ping replies.
- The `.exe` rule only sees unencrypted HTTP requests going to lab machines.

## Files

- [`suricata/myCustom.rules`](suricata/myCustom.rules): the four detection rules
- [`wazuh/`](wazuh): config blocks for the two agents and the manager
- [`screenshots/`](screenshots): evidence from the lab

The Sysmon config is [SwiftOnSecurity's](https://github.com/SwiftOnSecurity/sysmon-config), so it isn't copied here.

## Running it

1. Put the machines on one subnet and install Wazuh on Ubuntu Server using the [official guide](https://documentation.wazuh.com/).
2. Copy `myCustom.rules` to `/etc/suricata/rules/`, point `suricata.yaml` at it, then check it with `sudo suricata -T -c /etc/suricata/suricata.yaml`.
3. Install Sysmon with `.\Sysmon64.exe -accepteula -i sysmonconfig-export.xml`.
4. Add the config blocks from `wazuh/` and restart the agents and manager. Check your own agent IDs first with `sudo /var/ossec/bin/agent_control -l`.

Only run the attack tools on machines you own or have permission to test.
