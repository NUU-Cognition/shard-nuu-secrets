---
description: "Migrate a store of the previous version (store format 1) to NUU Secrets v2 when the task asks for it: read the guide, make the backup first (the backup clone with the tag before-v2, projects.toml, and each secrets.local.toml), check the versions, run the read-only steps (doctor, secrets store migrate --plan, a read of the plan file, refs fix --dry-run, pull --check), tell the operator before the apply (the other machines need the v2 CLI, and the old scripts stop), then run secrets store migrate --apply, the preview list, secrets refs fix --all, project add, pull --all, and the doctor checks, and report each write; the CLI update of each machine, the steps of the other machines, a Git commit in the store outside the CLI, and the lines of the .env files stay with the operator"
---

> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.

Run `flint shard start nsec` if you haven't already.

# Skill: Help With the Migration to v2

Move a store of the previous version (store format 1, CLI `0.3.0-beta.0` or earlier) and its project files to NUU Secrets v2 (store format 2, CLI `0.4.0-beta.0`). You run the steps of [[dev-knw-nsec-migrate_v2]] in their order: the backup first, then the read-only steps, then a notice to the operator, then the writes. The operator does the steps that need a person on another machine, a Git commit in the store outside the CLI, or a change of a line of a `.env*` file.

> [!warning] Operator hold
> On 2026-11-23 the operator said: do not migrate the secrets of the local repositories yet. Use this skill only when the task or the operator asks for the migration now. Else report that the store needs the migration, give the path of the guide, and stop.

# Input

- The store: its name in `secrets store list` and its URL
- Each repository with a `secrets.toml` of this store
- A path for the plan file, outside each repository (for example `~/secrets-migrate-<store>.toml`)
- The instruction of the task or the operator to start the migration now

# Actions

1. **Read the rules and the guide.** Read [[dev-knw-nsec-rules]] (Rules 1, 5, 6, 10, 13, and 15) and [[dev-knw-nsec-migrate_v2]] in full. The rules win over this skill and over the guide.

2. **Know what stays with the operator.** You can run each `secrets` command of the guide. These steps stay with the operator, also when a hint of the CLI or a `Next:` line names them:
   - the CLI update on each machine and in CI (`npm install -g …`, step 2 of the guide): an agent does not install the CLI;
   - the steps on each other machine of the team ([[dev-knw-nsec-migrate_v2]] § Each other machine of the team);
   - a Git commit or a revert in the store outside the CLI, also the rollback of the guide ([[dev-knw-nsec-rules]] § Rule 10);
   - a change of a line of `.env.local` or of another `.env*` file (step 11 of the guide, Rule 15): you report the names and the line numbers only;
   - a decision that needs a value, for example whether two old names hold the same value (a conflict of step 5 of the guide).

   Never run `secrets ui`, and never set `SECRETS_GITLEAKS=0`.

3. **Make the backup first.** The v2 CLI can change `projects.toml` when it loads a project (a v2 `secrets doctor`, or a v2 `--help` in a project folder), and then the old CLI refuses that file. Before each v2 command in a project folder, run step 1 of [[dev-knw-nsec-migrate_v2]] on this machine, with the exact commands of the guide:
   - the backup clone of the store (`git clone <url> store-before-v2`, outside the secrets home), the tag `before-v2`, and the push of that tag. The backup clone is not the store clone of the CLI. Do not open, decrypt, or change a file in it;
   - the copy of `projects.toml` and of each `secrets.local.toml` into `~/secrets-before-v2` (mode 700). These files hold names and paths, never a value. Copy them with the commands of the guide, and do not print them.

   When the task says that the operator made the backup, check that the folder `~/secrets-before-v2` exists and that the remote has the tag (`git ls-remote --tags <url> before-v2`), and continue. Report the backup folder, the backup clone, and the tag. Run the version checks below outside each project folder.

4. **Check the versions.**
   - `secrets --version`: it must be `0.4.0-beta.0` or later. A build from source must contain the commit `6ee9194` (the three migration fixes); `1aadb82` is not sufficient. `secrets --help` must list `pull` and `store`, and `secrets store migrate --help` must exist. Else ask the operator to install `npm install -g @nuucognition/secrets-cli@0.4.0-beta.0` (step 2 of the guide).
   - `secrets store list`: the store is in the list.
   - `secrets whoami`: the groups of this machine. The apply needs a machine with `dev`, `prod`, and `deploy`. Report the groups.

5. **Check the store.** Run plain `secrets doctor` in each project folder of the store (Rule 6). Read the `fail` lines:
   - `fail  store format 1 (no store.toml): … needs format 2 …`: the store needs the migration. Continue.
   - `fail  <path>/secrets.toml is not valid:` (or `secrets.local.toml`) with only the lines `env.<VAR>.ref must be secret://<project>/<VARIABLE>, …` and `env.<VAR>.ref: secret://<name> is a secret of the project "<p>": a ref can point only to the project shared or to the project itself …`: these are the old refs of a valid project of the previous version. They are expected until the refs fix (step 8 of the guide). Continue, and list them in the report.
   - `fail  preview: <VAR> → secret://<name> is not in the store` for a ref that is already valid in v2, to a name with a dev value and no preview value: before v2, preview read the dev value. This line is expected before step 7 of the guide. Keep the name for the preview list of step 7. A missing value of another environment is not expected.
   - `ok  store format 2 (store.toml): …`: the store needs no migration (`secrets store migrate --plan` also says `… has the store format 2: it needs no migration.`). Report it. When the project files still have old names, fix their refs with step 8 of the guide (step 9 below, `--dry-run` first). Then stop.
   - Each other `fail` line (another problem of a project file, a key, a recipient, or the store): act on it with [[dev-sk-nsec-diagnose]] first. The migration waits. When the operator still has the old CLI, ask the operator to run `secrets doctor` with it in each project: each project must show `0 fail` before the migration ([[dev-knw-nsec-migrate_v2]] § Before you start).

6. **Make the plan (read only).** The plan changes no store file and no project file. It writes only the plan file (names only, never a value). It refreshes the clone: follow the refresh rule of Rule 6, or add `--offline` after a plain `doctor`:

   ```sh
   secrets store migrate --plan --store <store> --projects <repo> --out <plan>
   ```

   Give `--projects` one time for each repository. The path of `<plan>` must have no symbolic link in any part (on macOS, not `/tmp`): else `BAD_PLAN`, and nothing is written. Use a path in the home folder. Do not add `--force` to replace a plan file that the operator edited: use another `--out`, or ask the operator.

7. **Read the plan.** Read the output and the plan file (it holds names only). Report to the operator:
   - the count line (`<n> name(s) of before v2, <n> project(s) in <n> file(s)`);
   - each conflict, by kind, with what the guide says to do (step 5 of the guide);
   - each line with `no preview value` in its comment: after the apply, it gets a preview value, or `preview` goes from its set (step 7 of the guide). Propose which one, when the task says if the app has a preview;
   - the names with no rename (`No rename for <n> name(s): …`): the apply writes only their sets and tags;
   - the collection records that become tag records;
   - each `secrets: warning:` line of the plan (a project file that the CLI cannot read).

   You can change `to`, `envs`, and `tags` of a line of the plan file when the task or the guide makes the change clear, for example `envs` with no `preview` for a secret of an app that has no preview (step 5 of the guide). Change nothing else in the file. A conflict that needs a decision of the operator goes to the operator. When the store changes after the plan, make the plan again (step 4 of the guide).

8. **Tell the operator, then apply.**
   1. Tell the operator before the apply. Add the report of step 7:

      ```text
      The store <store> is ready for the migration to the store format 2 (plan: <plan>).
      Before the apply: each other machine of the team, and each CI machine that runs secrets plan or secrets push, needs the CLI 0.4.0-beta.0 (step 2 of the guide). No other machine writes the store until the migration ends.
      After the apply: the old CLI refuses the store, and the old scripts (`secret …`, `secrets run`) stop.
      The apply is one commit and one push to the team store. The rollback is in the guide (§ Rollback).
      Tell me when the other machines are ready, or that no other machine uses the store.
      ```

      The apply waits for that answer: step 2 of the guide comes before step 6.
   2. Check for an inherited `SECRETS_GITLEAKS=0` (Rule 10). Then run the apply (step 6 of the guide):

      ```sh
      secrets store migrate --apply <plan>
      ```

      Read the `moved`, `kept`, and `no value` lines, the count line, the preview list, and the `Next:` line. Report the count line and the revision. A refusal (`PLAN_STALE`, `PLAN_MISMATCH`, `STORE_MISMATCH`, `BAD_PLAN`, and the others of the guide) writes nothing: follow the guide. A refusal of the secret scan: stop, and use [[dev-sk-nsec-diagnose]] (step 10).
   3. Act on each name of the preview list (step 7 of the guide). Give it its own preview value with [[dev-sk-nsec-request_value]] (a pipe, or the operator for a value that only the operator has). Or, when the task says that the app has no preview, remove `preview` from its set. Read the set first with `secrets env <name>`, and give the exact set: `dev, preview` gives `secrets env <name> dev`; `dev, preview, prod` gives `secrets env <name> dev,prod`. Never add an environment that the set does not have. Do not copy the dev value unless the task says that the two values are the same. When the task does not make the choice clear, ask the operator. Report each value (the name and the environment) and each set.

9. **After the apply: fix the refs.** Run the dry run of step 8 of the guide:

   ```sh
   secrets refs fix --all --projects <repo> --plan <plan> --dry-run
   ```

   Read the list (`<VAR>  secret://<old> → …`). Then run the change of the guide:

   ```sh
   secrets refs fix --all --projects <repo> --plan <plan> --yes
   ```

   This `--yes` confirms the plan of your dry run. It is not the `--yes` of a push. A line that the CLI does not change (a warning) goes to the operator. Report the changed refs. Then add the projects to the project index (step 9 of the guide): run `secrets project add <repo> --dry-run`, read the lines, then run `secrets project add <repo>`.

10. **After the refs fix: pull and check.**
   - Run `secrets pull --check --all`. Report each `line <n>: <VAR>` outside the block to the operator (step 11 of the guide). Never open the file, and never change the line. The operator removes these lines.
   - When no project has a line outside the block, run `secrets pull --all` (step 12 of the guide). Report each `pull` line (names and counts).
   - Run `secrets pull --check --all` again. Each project must be current.
   - Run `secrets doctor` in each project folder, with the path-safe check of step 13 of the guide. Report the folder, the exit status, and the last line of each, and each `fail` line. The goal is `exit 0` and `0 fail` in each project.

   A later app run is not a part of this skill.

11. **Find the old prefix.** Search the repositories for the old command, for example `grep -rn --include=package.json '"secret ' <repo>` and a search for `secrets run` in the documents. Report each file and line. You can change a script or a document when the task allows a change of the repository (`"secret next dev"` → `"next dev"`), with the commit rules of the repository. Never add `secrets pull` to the scripts. Then commit the changed `secrets.toml` files and the changed scripts and documents (step 14 of the guide) with the normal commit process of each repository. Never commit `.env.local`, another `.env*` file with values, `secrets.local.toml`, or the plan file.

12. **Report.** Give the operator: the versions, the groups, the format line, the backup, the plan path and its counts, the conflicts, the preview list and what you did for each name, each write that you ran (the apply with its revision, the values by name, the sets, the refs fix, the project add, and the pull), the `doctor` results, and the steps that stay with the operator (the other machines, CI, and the `.env*` lines). Never a value.

> [!headless]
> In a headless session, the notice of step 8 needs the operator. When your prompt relays that the operator has the notice and that the other machines are ready, run the migration. Else stop before the apply: put the notice, the report of step 7, and the next steps in the result. Set `flint orbh session set blockers "store <store>: the migration to format 2 waits for the notice to the operator"`. Do not wait. The other blockers of [[dev-hinit-nsec]] apply too, for example a value that only the operator has, a line outside the block, or a refusal of the secret scan.

# Output

- The backup: the backup clone, the tag `before-v2`, and the copies of the local files
- The versions, the groups of this machine, and the store format line
- The plan file (names only) and the report of its conflicts and its preview list
- The notice to the operator before the apply, then the writes of the migration in the order of [[dev-knw-nsec-migrate_v2]], each one reported
- After the writes: the changed refs, the old `.env*` lines (names and line numbers only) for the operator, and `secrets doctor` with `0 fail` in each project
