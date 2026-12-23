# Testing guide

1. Create one or two disposable Linux VMs (for example, Ubuntu LTS).
2. Create a dedicated automation account and configure SSH key authentication.
3. Add the VM address to `inventories/dev/hosts.yml`.
4. Test connectivity:

   ```bash
   ansible -i inventories/dev/hosts.yml linux -m ping
   ```

5. Run syntax checks and lint before connecting to hosts.
6. Run provisioning in check mode, inspect the diff, then apply in the lab.
7. Test patching only with snapshots/backups and a maintenance window.
8. Test SSH/firewall changes with console or out-of-band access available.
9. Test each incident action and deliberately test invalid actions.
10. For DR, create a marker only after a real backup succeeds; then test stale/missing marker failure.

A marker file only validates a timestamp convention. It does not prove backup integrity or restorability.
