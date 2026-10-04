# Backup and Restore

Your code is safe on GitHub. Your *state* — memories, conversations,
grants, beliefs, world snapshots, voice reference — lives only on
this machine (~1–2MB). Back it up.

```bash
jarvis backup create                    # snapshot + verify + retain last 10
jarvis backup list                      # inventory with verification status
jarvis backup verify --file <archive>   # re-check checksums anytime
jarvis backup restore --file <archive> --force   # refuse-safe restore
```

## Guarantees

- Every archive carries a manifest (file list + sha256). Creation
  verifies immediately; a failed verification is reported, never trusted.
- Restore needs `--force`, passes only verified archives, and refuses
  when presence claims the state (stop presence first).
- Excluded by design: Python venvs, model caches, pid/lock/temp files.
- Retention prunes to the newest 10 automatically.

## Restore drill (proves backups work)

```bash
jarvis backup create --dest /tmp/drill-test
jarvis backup verify --file /tmp/drill-test/jarvis-backup-*.tar.gz
```

A backup you have never verified is a rumor, not a backup.
