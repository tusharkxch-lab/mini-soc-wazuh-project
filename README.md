# mini-soc-wazuh-project
Mini SOC using Wazuh with Attack Simulation and Automated Response.

# mini-soc-wazuh-project

Mini SOC using Wazuh with Attack Simulation and Automated Response.

## Lab Architecture
- **Wazuh Server (`10.0.2.3`)**: Central Wazuh Manager handling log collection, FIM (`syscheck`), system inventory (`syscollector`), and Active Response (`firewall-drop` triggered on rule `100100` with a `600s` timeout).
- **Victim VM (`10.0.2.4`)**: Monitored host running Wazuh agent and `iptables` firewall rules.
- **Kali VM**: Attack simulation node used for connectivity checks and SSH attempts against the victim VM.

## Uploaded Lab Files
- `agent-ossec.txt`, `iptables-rules.txt`, `wazuh-status.txt` (Victim VM)
- `manager-ossec.txt`, `wazuh-manager-status.txt` (Wazuh Server)
- `kali-commands` (Kali VM)

## Key Capabilities
- Centralized log monitoring and endpoint visibility
- File Integrity Monitoring (FIM) and inventory collection
- Attack simulation and automated firewall response (`firewall-drop`)
