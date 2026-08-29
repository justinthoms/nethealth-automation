# NetHealth Automation

An Ansible-based network health-check project for Arista EOS devices.

## Features

- Arista EOS command automation
- Device version and system checks
- Interface status
- IP interface status
- Routing table
- BGP summary
- VLAN and ARP checks
- CPU information
- ICMP reachability test to `1.1.1.1`
- Automated HTML health report

## Requirements

- Linux
- Ansible Core
- Docker is not required
- SSH/CLI access to Arista EOS devices
- `arista.eos` and `ansible.netcommon` collections

## Installation

```bash
ansible-galaxy collection install -r requirements.yml
```

## Configure Inventory

Edit:

```text
inventory/hosts.yml
```

Replace the example management IP and username with your lab/device details.

Do not commit real passwords or secrets.

For a quick lab test, you can provide the password at runtime:

```bash
ansible-playbook playbooks/network_health.yml --ask-pass
```

For production, prefer Ansible Vault or another secret-management system.

## Run

```bash
ansible-playbook playbooks/network_health.yml
```

The generated report will be written to:

```text
reports/<device>_health_report.html
```

## Project Roadmap

- Parse ping latency and packet loss into KPIs
- Multi-device reporting
- CSV export
- Scheduled reports
- Alerting integration
- Multi-vendor support

## Author

Network automation learning project built with Ansible and Arista EOS.
