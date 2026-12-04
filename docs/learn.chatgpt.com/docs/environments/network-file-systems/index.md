---
source_type: 'learn'
source_area: 'learn_environments'
source_url: 'https://learn.chatgpt.com/docs/environments/network-file-systems'
source_kind: 'learn_markdown'
---

# Run Codex with an NFS home directory

Source: https://learn.chatgpt.com/docs/environments/network-file-systems

> For the complete documentation index, see [llms.txt](https://learn.chatgpt.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

If Linux hosts share a [Codex home](https://learn.chatgpt.com/docs/config-file/config-advanced#config-and-state-locations) (`~/.codex` by default) over Network File System (NFS), migrate its SQLite databases before using the CLI or the [Codex app over SSH](https://learn.chatgpt.com/docs/remote-connections#connect-to-an-ssh-host) across hosts. For [independent batch jobs](#run-independent-batch-jobs), keep SQLite local.

## Migrate an existing NFS home

Stop Codex on **every host**, then migrate **once per shared home**. If you’re recovering from a migration error, follow the [recovery steps](#frequently-asked-questions).

- Check `codex --version` on each host. Use a build with `codex migrate-nfs-db`, such as [Codex CLI 0.166.0](https://github.com/openai/codex/releases/tag/rust-v0.166.0).
- Confirm that all hosts use the same [SQLite directory](https://learn.chatgpt.com/docs/config-file/environment-variables#core-locations). Ask your storage administrator to verify that a lock on one host blocks conflicting locks on another. If it doesn’t, keep SQLite local.

### 1. Stop Codex on every host

<WarningTip title="Save your work first">
  Pause scheduled jobs and anything that might restart Codex. Check every host,
  including SSH backends. A single writer can corrupt the database during
  migration and lose changes to goals or memories.
</WarningTip>

On each host, you can start a helper in a temporary local home. Confirm that managed storage settings won’t redirect it to the shared home. You may need to sign in again.

```sh
helper_home=$(mktemp -d /tmp/codex-nfs-helper.XXXXXXXX) &&
  CODEX_HOME="$helper_home" CODEX_SQLITE_HOME="$helper_home" \
  codex --no-daemon --cd "$helper_home" \
    'Help me stop Codex on this host before an NFS migration.
Ask which shared home and SQLite directory I use. Identify my other
Codex sessions, app servers, daemons, and jobs that use them.
Show me what is running. Help me close apps and sessions normally.
Ask before stopping anything. Use the original home for daemon commands.
Never force quit or stop unrelated or unidentified processes.
Do not restart anything or run the migration. Report any remaining writers.'
```

`--no-daemon` bypasses an existing daemon and leaves it running. To stop a daemon that uses the shared home, run `codex app-server daemon stop` in your usual shell on that host.

### 2. Exit the helpers and migrate on one host

Exit every helper. Confirm that all clients using the shared home have stopped. Keep them stopped until migration succeeds.

In the home owner’s usual shell, check that `CODEX_HOME` selects the intended shared home (`~/.codex` if unset). Leave the SQLite and log directories unchanged. Preserve existing backups and run this command once.

```sh
codex migrate-nfs-db
```

Keep each backup directory listed under `WAL backup` intact, including the database and its sidecar files. If migration fails, leave clients stopped and follow the [recovery steps](#frequently-asked-questions).

## Resume a conversation

If the command reports `Skipped logs database`, check its location. A logs database on local disk needs no further action. If it’s on NFS, confirm it uses `DELETE` journal mode or move it to local disk before reopening Codex on another host.

After migration succeeds, open the same project on another host as the same user. Resume a familiar conversation in the app or run [`codex --no-daemon resume`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-resume). Check that your last turn is there and that you can continue the conversation.

## Why NFS can break SQLite

The Codex app and terminal UI use a SQLite index to list conversations. The databases also store goals and memory-processing state. On local disk, Codex normally uses write-ahead log (WAL) mode. Processes on different hosts can’t share the memory that WAL needs.

When Codex detects Linux NFS, it creates databases in rollback-journal mode (`DELETE`), which uses file locks instead. Migrate existing WAL databases before opening them from another host.

Codex also saves conversation events in `rollout-*.jsonl` files. These can already live on NFS because one process writes each rollout at a time. Migrating SQLite leaves those files in place.

## Run without the daemon

In [daemon mode](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-manage-the-background-server-with-daemon), the CLI connects to a background server that stays running between sessions. Its Unix socket works only on the host that started it. We recommend running the CLI without the daemon when hosts share a Codex home over NFS.

To keep the CLI from starting it again, set `daemon_auto_start` to `false` under `[features]` in your shared `config.toml`.

```toml
[features]
daemon_auto_start = false
```

For a single CLI session, pass [`--no-daemon`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-global-flags). This flag also bypasses a daemon that’s already running.

## Move diagnostic logs to local disk

**Optional, recommended after migration.** Diagnostic logs help you investigate errors and slow launches. Writing them locally reduces traffic on NFS.

Create a private, writable log directory on each host. Set `log_dir` in the user’s `config.toml` to the absolute path for that user. For example, Alice might use this setting.

```toml
log_dir = "/var/local/codex/alice/logs"
```

New logs go to that directory. Older logs stay in place.

A managed `sqlite_home` keeps the SQLite logs database in the required
  directory even when you set `log_dir`. See [managed
  configuration](https://learn.chatgpt.com/docs/enterprise/managed-configuration).

## Enforce the journal mode across a fleet

First stop all clients on every host that uses an affected home. The setting carries the name `unsafe` because converting a database while another host writes to it can corrupt it.

With clients stopped, add this setting to the hosts’ [managed configuration](https://learn.chatgpt.com/docs/enterprise/managed-configuration) in `/etc/codex/requirements.toml`.

```toml
unsafe_enforce_sqlite_journal_mode = true
```

The setting applies to every user on the configured hosts. The next time a user opens Codex, it automatically migrates existing WAL databases as it opens them for writing on NFS. For each shared home, let the migration finish on one host before reconnecting other hosts. If migration fails, leave other clients stopped and follow the [recovery steps](#frequently-asked-questions).

## Run independent batch jobs

If an unattended job doesn’t need your interactive session history, run [`codex exec`](https://learn.chatgpt.com/docs/non-interactive-mode) with a Codex home on the worker’s local disk. If session files need to stay on NFS, set `CODEX_SQLITE_HOME` to a private local directory for each job so workers don’t contend for the same database.

- **Keep a conversation record.** Give each job a private, durable `CODEX_HOME` for its rollout and a private, host-local `CODEX_SQLITE_HOME` for its database. The worker’s index is separate from your interactive index. Keep the rollout under `$CODEX_HOME/sessions/` if you need to inspect the job after the worker exits.
- **Keep only the result.** Put the job home on local disk and run [`codex exec --ephemeral`](https://learn.chatgpt.com/docs/non-interactive-mode). It skips saving a resumable session. Use `-o` to write the final response to a durable file or `--json` to stream events to your job runner.

For a job that needs a rollout, have the scheduler create both directories and provision authentication and configuration for the job home. Replace the example paths with this job’s durable Codex home and worker-local SQLite directory. A managed or configured `sqlite_home` takes precedence over `CODEX_SQLITE_HOME`.

```sh
CODEX_HOME="/mnt/nfs/codex/jobs/job-1234" \
CODEX_SQLITE_HOME="/var/local/codex/jobs/job-1234" \
  codex exec "Summarize this repository's build steps."
```

## Frequently asked questions

<ToggleSection title="How can I tell whether an error is related to NFS?">

A migration error such as `cannot open source database exclusively` means Codex couldn’t lock the database. Another client can cause this on local disk too. On Linux, run `findmnt -T "$DB_PATH"` with the path to the affected database. If it reports `nfs` or `nfs4`, check for writers on every host and ask the storage administrator to verify cross-host locking on that mount. Stop the remaining clients before retrying.

</ToggleSection>

<ToggleSection title="What should I look for in the migration output?">

For each database, Codex prints `Migrated database:` and `WAL backup:`, or `Already in DELETE mode:`. If you rely on group permissions or extended access rules, verify those after migration and before reopening clients.

If `log_dir` was already set, the command skips the logs database. Before sharing that database across hosts, make sure it uses `DELETE` or keep it on local disk.

If you see `No databases found.`, check the [effective SQLite directory](https://learn.chatgpt.com/docs/config-file/environment-variables#core-locations) for the user who owns the home. If local staging space is insufficient, choose a host-local directory with enough space and pass its absolute path with `--staging-dir`.

</ToggleSection>

<ToggleSection title="How do I recover after a failed migration?">

Keep other clients stopped. Save the exact error, the database path, and the printed backup path. Some databases may already have migrated. Keep the original database and its sidecar files together in their backup directory. After resolving a lock or space error, rerun `codex migrate-nfs-db` on the same host. For an integrity error or a missing replacement, work from copies before restoring anything. Session rollouts can help rebuild conversation history. Recovering SQLite-only state, including goals, requires an intact database.

To have Codex recover the database, first confirm that managed storage settings won’t redirect writes to the affected home. Run this command on the same host. It starts a separate CLI session in a temporary workspace on local disk. You may need to sign in again.

Codex can repair local copies and ask for permission to restore them. Check the destination path before you approve the restore.

```sh
recovery_home=$(mktemp -d /tmp/codex-nfs-recovery.XXXXXXXX) &&
  CODEX_HOME="$recovery_home" CODEX_SQLITE_HOME="$recovery_home" \
  codex --no-daemon --cd "$recovery_home" \
    --sandbox workspace-write --ask-for-approval on-request \
    'Recover my database after a failed Codex NFS migration.
Ask me for the error, database path, and backup path. If the backup
path is unknown, look for <database_filename>_wal_migration_backup.
Confirm all clients using the shared home have stopped.
Run codex doctor with my original CODEX_HOME and CODEX_SQLITE_HOME
settings for that command only. Ask me for those settings if needed.

Keep the backups intact. Copy the database and its sidecar files into
a new local directory. Repair the copy and migrate it to DELETE mode.
Check SQLite integrity and confirm DELETE mode. Stop if either check fails.
Show me the destination and ask for permission to restore the database.
Once approved, move any existing database and sidecars aside, install
the recovered copy, and repeat both checks.'
```

</ToggleSection>
