## Getting Started

### Prerequisites

- Python 3
- Ansible
- SSH access to Cisco IOS devices

### Installation

Clone the repository:

```bash
git clone https://github.com/Alex-Musa/ansible-lab.git
cd ansible-lab
```

Install the required Ansible collections:

```bash
ansible-galaxy collection install -r requirements.yml
```

### Usage

Create an inventory file and configure your lab device
connection parameters.

Validate playbook syntax before execution:

```bash
ansible-playbook Cisco_Vlan.yaml --syntax-check
```

Test all configuration changes in a lab environment
before deploying to production.

### Security

- Never store passwords in plain text.
- Use Ansible Vault for sensitive credentials.
- Follow change management procedures.
- Back up device configurations before making changes.
