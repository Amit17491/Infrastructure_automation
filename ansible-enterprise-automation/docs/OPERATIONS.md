# Operational controls

- Use separate inventories and credentials per environment.
- Use Ansible Vault or an enterprise secrets manager; never store secrets in Git.
- Restrict sudo permissions to the commands/modules required by the automation.
- Require change approval and maintenance windows for patching and security changes.
- Start patching with a canary group and a small serial batch.
- Preserve out-of-band access before changing SSH or firewall settings.
- Centralize logs and execution records.
- Define rollback/recovery using tested VM images, snapshots, or application recovery procedures.
- Run restore tests and record measured RTO/RPO.
- Pin dependencies and GitHub Actions to reviewed immutable versions before production use.
