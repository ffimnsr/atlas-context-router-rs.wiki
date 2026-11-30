# Backups and Restore

Every non-dry-run `atlas build` and `atlas update` takes an online, WAL-safe
snapshot of `.atlas/worldtree.db` before writing, then runs
`PRAGMA quick_check` on the copy. Backup or quick-check failure aborts the run;
`--no-backup` skips the snapshot explicitly.

```bash
atlas backup                    # worldtree.db, keep 2
atlas backup --db all --keep 2  # worldtree + context + session
```

Config lives in `.atlas/config.toml`:

```toml
[maintenance]
backup_before_write = true
backup_keep = 2          # valid range 1..=2; larger values are rejected
backup_watch_batches = false
```

At most two `worldtree-<UTC>.db` backups are kept under `.atlas/backups/`;
rotation runs after every successful backup. Watch mode takes one backup at
start and skips per-batch snapshots unless `backup_watch_batches = true`.

## Restore

Restore is manual:

1. Stop every Atlas process (CLI, MCP server, watch loop).
2. Copy the chosen backup over `.atlas/worldtree.db`.
3. Run `atlas db-check`, then `atlas status`.

Related pages:

- [cli-reference](cli-reference)
- [setup-and-installation](setup-and-installation)
- [architecture-and-data-model](architecture-and-data-model)
