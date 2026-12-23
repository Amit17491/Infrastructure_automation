# Enterprise Infrastructure Automation Platform

A modular Ansible portfolio project demonstrating five infrastructure automation workflows:

1. Enterprise Linux patch management
2. Standardized server provisioning
3. Security hardening
4. Allowlisted incident remediation
5. Backup freshness and DR-readiness validation

> **Important:** This is a production-oriented reference implementation, not a drop-in production system. Test in disposable VMs first. Adapt package managers, SSH access, firewall rules, maintenance windows, backup integrations, and recovery procedures to your environment.

## Architecture

```text
Monitoring / ITSM / CI
        |
        v
Approved Ansible execution
        |
        +--> Patch management
        +--> Server provisioning
        +--> Security baseline
        +--> Incident remediation
        +--> Backup / DR validation
        |
        v
Managed Linux hosts
```

## Requirements

- Python 3.10+
- Ansible Core (see `requirements.txt`)
- Linux managed nodes with SSH and Python 3
- A dedicated automation account with controlled sudo access
- Tested out-of-band access before security/firewall changes

## Quick start

```bash
python -m venv .venv
# Windows Git Bash:
source .venv/Scripts/activate
# Linux/macOS:
# source .venv/bin/activate

pip install -r requirements.txt
ansible-galaxy collection install -r collections/requirements.yml
ansible-inventory -i inventories/dev/hosts.yml --graph
```

Edit `inventories/dev/hosts.yml` with your lab host address and user. Do not commit real hostnames, IPs, passwords, private keys, or vault passwords.

## Validate before execution

```bash
ansible-playbook -i inventories/dev/hosts.yml playbooks/server_provisioning.yml --syntax-check
ansible-lint
```

Check mode is useful but not supported by every module:

```bash
ansible-playbook -i inventories/dev/hosts.yml playbooks/server_provisioning.yml --check --diff
```

## Run examples

Provisioning:
```bash
ansible-playbook -i inventories/dev/hosts.yml playbooks/server_provisioning.yml
```

Patch management (explicit opt-in):
```bash
ansible-playbook -i inventories/dev/hosts.yml playbooks/patch_management.yml \
  -e patch_apply=true
```

Security hardening (explicit opt-in; verify access and firewall policy first):
```bash
ansible-playbook -i inventories/dev/hosts.yml playbooks/security_hardening.yml \
  -e security_apply=true
```

Allowlisted incident remediation:
```bash
ansible-playbook -i inventories/dev/hosts.yml playbooks/incident_remediation.yml \
  -e incident_id=INC001 -e incident_action=restart_nginx
```

Backup freshness / DR readiness:
```bash
ansible-playbook -i inventories/dev/hosts.yml playbooks/backup_dr_validation.yml
```

## Project design

- Reusable roles with defaults and handlers
- Separate environment inventories
- Explicit opt-in flags for disruptive workflows
- Allowlisted remediation actions; no arbitrary shell commands from alert payloads
- Pre-checks and post-checks where applicable
- CI syntax validation and linting
- No secrets or production endpoints committed

## Production-readiness work still required

- Pin every GitHub Action to a reviewed full commit SHA.
- Pin Ansible collections and Python dependencies to reviewed versions.
- Add Molecule/integration tests against supported Linux distributions.
- Integrate a real secrets manager (for example, CyberArk or Ansible Vault).
- Integrate monitoring, CMDB, ITSM, backup platform, and centralized logging.
- Define canary strategy, maintenance windows, approvals, rollback/recovery, RTO/RPO.
- Test SSH/firewall changes with out-of-band recovery.
- Validate all playbooks in your target OS images and network topology.

## Suggested portfolio evidence

Add architecture screenshots, CI run links, test results from disposable VMs, sample redacted execution output, and measured outcomes only after you have actually tested them.
