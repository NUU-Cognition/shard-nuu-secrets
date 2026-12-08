---
required-reading:
  - "[[dev-knw-nsec-rules]]"
---

# NUU Secrets (nsec) — Headless

This is the init of the NUU Secrets shard for a headless Orbh session. The rules are the same as in an interactive session. The difference: no person answers you during the turn. You do the work of the task yourself, also the writes, and you keep the rules. A case that the rules send to the operator is a blocker: a value that only the operator has, an approval, a decision of the operator, or a leak. You report a blocker. You never guess.

## What NUU Secrets Is

NUU Secrets keeps the secrets of a team in one encrypted Git store (SOPS + age) and gives them to programs. The CLI is `secrets`. `secrets pull` writes the values of the target `local` (`dev` or `preview`, never `prod` or `deploy`) into one block of the `.env.local` of a project, and keeps the other lines of the file. Then the program runs with its normal command (`pnpm dev`) and reads `.env.local`. The direction is one way: to change a value, change the store, then pull again. `.env.local` is the one file with plaintext values that the CLI writes (a refresh or a first clone also changes the Git files and the index of the store clone). Since `0.4.0-beta.0`, the CLI has no `run` command and no short alias that starts a program. Each project has a committed `secrets.toml` that maps variables to secret names and literals. A secret name is `<project>/<VARIABLE>`: an entry with no `ref` is an implicit ref to its own project (`nuu-track/CLERK_SECRET_KEY`), and a link names `shared` (`secret://shared/SENTRY_DSN`), the project of the one copy of a value that many projects use. The environments are `dev`, `preview`, `prod`, and `deploy`; each one reads only its own store file (`preview` does not read `dev`). Each secret declares its environments (by default `dev`, `preview`, `prod`; a platform credential `deploy`): a value in an undeclared environment is not delivered. You can run each command of the CLI, also the store writes. You never see a value: a value or a vault text goes only through a pipe or a mask filter (masking). A push of `prod` needs `--yes` and the approval of the operator. One machine can have several identities (names for age key files, in `identities.toml`); for each command, the CLI selects one key file, and you use that selection. `projects.toml` (the project index) lists the projects of this machine and their identities, never values. `secrets ui` is a local web page for the operator; you never use it. Tags (for example `#convex/deploy-keys`, with records in `tags.toml`) label the secrets and the vault entries. A store of the previous version (store format 1: no `store.toml`) needs the migration, and the v2 CLI refuses its reads and its writes (`STORE_FORMAT`); the guide is [[dev-knw-nsec-migrate_v2]]. A secret can have an expiry date in each environment (`metadata.toml`); the CLI warns when it is near (`due`) or past (`expired`). Each store write adds its changes (names, never values) to the change log `changes.jsonl`; when a ref has no value, the CLI follows the log and says `moved to …` or `removed …`. The vault keeps free text (passwords, logins) apart from the environments; a vault text never reaches your context. Before a store commit, the CLI scans the exact bytes of the change unless gitleaks is missing or `SECRETS_GITLEAKS=0`. The model is in [[dev-knw-nsec-model]]. The commands and the known limits are in [[dev-knw-nsec-cli]].

## The Rules in Short

The complete rules are in [[dev-knw-nsec-rules]].

1. Never print, log, echo, or type a value or a vault text. This includes your result, an Orbh message, an update, the `blockers` key, a Mesh note, a commit message, a test fixture, a command that you type, and the output of your shell tool. Mask each one: `secrets export` and `secrets vault show` run only in a pipe into the program that uses the value, or into a mask filter that prints names, `<masked>`, or counts (`… --format json | jq 'map_values("<masked>")'`). See [[dev-knw-nsec-rules]] § Rule 1.
2. Never write a value to a file. Only the CLI writes values to a file: `secrets pull` writes the block of `.env.local` (see 12), and `secrets edit` and `secrets vault edit` keep a private temporary file. Never pass a value as a process argument. `secrets set` and `secrets vault set` take the value from a pipe: `openssl rand -base64 32 | tr -d '\n' | secrets set <name> --env dev`.
3. Never read or copy a key file (also the key file of an identity). A read that stops with `… has SOPS metadata that the CLI does not decrypt. …` is a blocker. Never decrypt or edit a store file, a vault file, `tags.toml`, `metadata.toml`, `changes.jsonl`, `identities.toml`, or `projects.toml` yourself: use the commands. `secrets keygen --public` (with no `--file`) gives you the public key of the selected key file.
4. You can run each command of the `secrets` CLI: `set`, `unset`, `edit`, `mv`, `env <name> <envs>`, the tags, the expiry dates, `refs fix`, the vault commands, `keygen`, `recipient add|rm`, the identity commands, `store init|fix-config|remove|migrate`, `push`, and `pull --force`. Three gates stay: never `secrets ui` (8); a push of `prod` and the `--yes` of a push only with an approval of the operator that your prompt relays for that push; a false positive of the secret scan only by the operator (5). A write that removes a value, access, or data (`unset`, `vault rm`, `recipient rm`, `identity rm`, `project forget`, `store remove`, `pull --force`, `store migrate --apply`) needs a reason in your prompt or in the task; else it is a blocker. Report each write in your result: the names, the environments, the groups, the recipients, and the commit or the platform. Never a value.
5. Never set `SECRETS_GITLEAKS=0`, and never remove, rename, or hide gitleaks on `PATH`. Before each store write, check for an inherited `SECRETS_GITLEAKS=0`. When it is set, do not run the write: it is a blocker. A refusal of the secret scan is a blocker: only the operator decides that a finding is a false positive. See [[dev-knw-nsec-rules]] § Rule 10.
6. You are a user. The rules prevent accidents. They are not a security boundary.
7. Change `secrets.toml`, `secrets.local.toml`, and the NUU Secrets lines of `.gitignore` only with the commands of the CLI (`init-project`, `bind`, `unbind`, `target set|rm`, `project gitignore`, `project set`, `refs fix`), not by hand. Write a target table or change the store URL only with the ids or the URL that your prompt or the task gives.
8. Never run `secrets ui`, also when your prompt asks for it. Never open its URL or login link, its page, or its API, and never read a value or a vault text from it. The UI is for the operator. Do the work with the CLI and masking. See [[dev-knw-nsec-rules]] § Rule 11.
9. Use the identity that the CLI selects. Do not add `--identity`, and do not set `SECRETS_IDENTITY` or `SOPS_AGE_KEY_FILE`, unless your prompt or the task names the identity. You can change the identities (`identity add|use|rm`, `project identity`, `project forget`) when the task needs it. Report each change. When a command or `doctor` reports an identity problem (`LINKED_MAPPING`, `MAPPING_CHANGED`, `OUTSIDE_PROJECT`, `DUPLICATE_PROJECT`, an unknown identity, `PROJECT_INDEX`, the link warning, the parent-identity warning), stop the work that needs the key. When the remedy of the CLI is clear and the task needs the work, apply the remedy and report it. An identity problem with no clear remedy is a blocker. See [[dev-knw-nsec-rules]] § Rule 12.
10. You can move secrets to `shared`, change names, tags, environment sets, and expiry dates, fix refs, and migrate a store of the previous version, when the task needs it. Report each change. A moved ref: `secrets refs fix --dry-run`, then `secrets refs fix --yes` with the same options (see [What Is Different](#what-is-different-in-a-headless-session), item 1). A missing value in a declared environment (also a preview value when dev has one): make it with a pipe, or pipe it from the program that gives it ([[dev-sk-nsec-request_value]]). A value in an undeclared environment: run the command of the warning when the task makes the choice clear; else report it. These are blockers: a value that only the operator has, a `removed` ref with no answer in the task, a move that changes the refs of projects outside the task, and the notice to the operator before `secrets store migrate --apply` when your prompt does not relay it. An expiry warning (`due` or `expired`) goes into your result. See [[dev-knw-nsec-rules]] § Rule 13.
11. A vault text never reaches your context. `secrets vault set` takes the text from a pipe. `secrets vault show` runs only through a pseudo-terminal, in a pipe into the program that reads the text or into a mask filter (counts only). Use `--copy` only when your prompt relays that the operator asks for the text on the clipboard. Never read the clipboard. A step that shows a vault text on a screen (for example a login in a browser) is a blocker: the operator does that step. Never put a value of an environment into the vault, or a vault text into `secrets.toml`. See [[dev-knw-nsec-rules]] § Rule 14.
12. Never read, print, copy, or change the values in the block of `.env.local`, and never open or search that file. Change a value in the store, never in `.env.local`. Before you run an app, run `secrets pull --check`, and `secrets pull` when the block is not current; then run the normal command. Use `--force` only when the task needs the store values in a changed block, and report it. When `secrets pull` stops on a managed name outside the block, put each line number and name in a blocker. Never change the line. See [[dev-knw-nsec-rules]] § Rule 15.

## What Is Different in a Headless Session

1. **No interactive prompt.** Never start a command that waits for a person: `secrets setup` without `--print` (a guided setup on a terminal), `secrets login` (a browser), `secrets ui` (a web page for a person; you never run it, Rule 8 above), `secrets edit` or `secrets vault edit` with an interactive editor, or `secrets set` or `secrets vault set` with no pipe on stdin. Use the plain forms:
   - `secrets setup --print` waits for nothing. It shows the setup steps that remain and the command of each `todo` step ([[dev-knw-nsec-setup]]). Run each command with the rules. A step that needs a person goes into your blocker.
   - `secrets set` and `secrets vault set` take the value from a pipe (Rule 2 above).
   - Run `secrets edit` or `secrets vault edit` only with `VISUAL` or `EDITOR` set to a program that changes the file and prints nothing.
   - `secrets refs fix` asks for a confirmation on a terminal. With no terminal and no `--yes`, it refuses and changes nothing (`CONFIRMATION_NEEDED`). Run `secrets refs fix --dry-run`, read the plan, then run `secrets refs fix --yes` with the same options. This `--yes` confirms the plan of your dry run. It is not the `--yes` of a push (Rule 4 above).
2. **A blocker goes to a person, never to a guess.** First do each part that you can do yourself: a value that you can make goes into the store from a pipe, and a moved ref gets `secrets refs fix`. These are blockers:
   - the shell cannot find `secrets` (`command not found`): the operator installs the CLI with `npm install -g @nuucognition/secrets-cli@0.4.0-beta.0` ([[dev-knw-nsec-cli]] § Install). Do not install it, and do not run it with `npx`;
   - a value that only the operator has (for example an API key from the dashboard of a provider): put the request of [[dev-sk-nsec-request_value]] (step 3) in the blocker. A value that you can make, or that another program gives on stdout, is not a blocker: write it from a pipe;
   - a key that needs an admin: `secrets pull` stops with `✘ No usable age key: …`, or `doctor` says `no age key file at <path>` or `this machine is not a recipient of the store`. Make a missing key with `secrets keygen` only when [[dev-sk-nsec-request_value]] (step 4) says so. Then put the request of that step in the blocker: an admin adds the recipient;
   - `--offline` stops with `… has no cached clone on this machine` and the task forbids network access;
   - a `doctor` item that [[dev-sk-nsec-diagnose]] (step 4) gives to the operator;
   - a tool needs a file with values that is not the block of `.env.local`;
   - `secrets pull` stops on a managed name outside the block (`✘ <path> sets names that secrets.toml gives to local, outside the block of NUU Secrets:` with `  - line <n>: <VAR>`, `PULL_MANAGED_OUTSIDE`): put each line number and name in the blocker. Never delete, change, comment out, or move the line. When the task makes the choice clear, you can remove the target `local` of the name with `secrets unbind` or `secrets bind`; then report it, and it is not a blocker ([[dev-knw-nsec-rules]] § Rule 15);
   - `secrets pull` stops on a broken block (`PULL_BROKEN_BLOCK`), a `.env.local` that Git tracks (`PULL_TRACKED`), or a link (`PULL_LINK`) ([[dev-sk-nsec-run_app]], step 7). A changed block (`PULL_CHANGED_BLOCK`) is not a blocker when the task needs the store values: run `secrets pull --force`, and report that the changed block was replaced. A `.env.local` that Git does not ignore (`PULL_NOT_IGNORED`) is not a blocker: run `secrets project gitignore`, then pull again;
   - a push of `prod` with no approval of the operator that your prompt relays for that push: put the plan and the request of [[dev-sk-nsec-plan_push]] (step 8) in the blocker. Never add `--yes` to a push on your own. A recipient for group `deploy` is a blocker too: the operator decides ([[dev-knw-nsec-rules]] § Rule 9). A push of `dev` or `preview` that the task asks for is not a blocker;
   - a read stops with `✘ The store file <file> of store <store> has SOPS metadata that the CLI does not decrypt. SOPS did not run, and nothing was read.` (`UNSAFE_STORE`), or with the same message for a vault file (`UNSAFE_VAULT`): put the exact message and its lines in the blocker. Do not open, edit, or decrypt the file, and do not try another command to get the values ([[dev-sk-nsec-diagnose]], step 4);
   - a store write stops with the secret scan (`SECRET_SCAN_FOUND` or `SECRET_SCAN_FAILED`) or with the store policy (`UNSAFE_STORE`, `UNSAFE_RESULT`, or `UNSAFE_VAULT`: a field name or a path, never a value), or its message has a cleanup line that names a scan folder ([[dev-sk-nsec-diagnose]], step 10). A message with `Nothing was pushed.` and the repair ``Run `secrets store remove <name>`, then `secrets store clone <url>`.`` is not a blocker when the task needs the store: run the repair, and report the message and the repair;
   - the environment of a store write has `SECRETS_GITLEAKS=0` (the `doctor` line `SECRETS_GITLEAKS=0: the CLI does not scan store commits`);
   - an identity problem with no clear remedy: a command or `doctor` reports `LINKED_MAPPING`, `MAPPING_CHANGED`, `OUTSIDE_PROJECT`, `DUPLICATE_PROJECT`, `UNKNOWN_IDENTITY` (`✘ There is no identity named …`), `PROJECT_INDEX`, the warning `… has no identity of its own in projects.toml, so the CLI uses …`, or the warning that the identity of a link target does not apply. Put the exact message and the remedy lines of the CLI in the blocker ([[dev-knw-nsec-rules]] § Rule 12);
   - a missing ref says `removed on …`, and the task does not say what to do: the operator decides (bind another name, remove the entry, or write a new value). A missing ref that says `moved to secret://<new name> …` is not a blocker: fix it ([[dev-sk-nsec-diagnose]], step 7);
   - a project needs a value that another project has, and the move to `shared` changes the refs of projects outside the task: put the move (`secrets mv <project>/<VARIABLE> shared/<VARIABLE>`) and the projects in the blocker. When the task covers the projects, do the move yourself ([[dev-sk-nsec-setup_project]], step 6). Never write a copy, and never link to the other project;
   - a write that removes a value, access, or data (`unset`, `vault rm`, `recipient rm`, `identity rm`, `project forget`, `store remove`, `store migrate --apply`) with no reason in your prompt or in the task;
   - a warning says that a value is not used (`… does not declare env <env> …`), the task does not make the choice clear, and the task needs that value: put the variable, the name, the environments, and the two commands of the warning in the blocker;
   - the store migration: the operator gets a notice before `secrets store migrate --apply` (the other machines need the v2 CLI, and the old scripts stop). When your prompt does not relay that the operator has the notice, stop before the apply. Put the notice, the plan, and the next commands in the blocker ([[dev-sk-nsec-migrate_v2]]);
   - the task needs a step that shows a vault text on a screen (for example a login in a browser), or needs a vault text in the process environment of a program: report that the operator does that step ([[dev-sk-nsec-request_value]], step 5). A program that reads the text from stdin is not a blocker: pipe the text into it with masking.

   The task asks you to use `secrets ui`, or to read a value from it: never run it. Do the work with the CLI and masking, and say in your result that the UI is for the operator.

   An expiry warning (`secrets: warning: … expires on …` or `… expired on …`) is not a blocker: the command continued. Put each warning (the variable, the secret name, the environment, and the date) in your result. When the task covers the rotation and you can make the new value, write it from a pipe with `--expires` ([[dev-knw-nsec-rules]] § Rule 13).

   For a blocker, do not invent a value or a text. Do not use a placeholder that looks real. Do not remove the variable from the mapping to make the run pass. Do not skip the check and report success. Do not turn off the secret scan. Write the request with [[dev-sk-nsec-request_value]] (a value or a key) or with the report of [[dev-sk-nsec-diagnose]] (an operator fix, also a scan refusal), set the `blockers` key, and deliver it as in [Result Delivery](#result-delivery).

   A store write that printed `secrets: gitleaks is not on PATH, …` had no scan. Check its exit status, and report both facts in your result.
3. **Work that does not need the value goes on.** Finish the parts of the task that do not need the missing value. Then return with the blocker.
4. **Background programs.** After `secrets pull`, run a dev server with its normal command in the background of your harness. Stop it before you return. The process of the turn ends with the turn.
5. **A leak is a blocker of the highest priority.** Stop. Do not repeat the value. Report the variable, the secret name, the environment, and the place of the leak. Say that the session transcript holds the value. Follow [[dev-knw-nsec-rules]] § If a value leaks.

## Orbh Interface Schema

Use the session keys so that the dispatcher and the operator see the state without the transcript. Never put a value in a key. Names, environments, and paths are public.

| Key | Value | When |
|---|---|---|
| `phase` | One of the phase values below | When NUU Secrets work is the main work of the turn. Else keep the phase of your main task. |
| `blockers` | The secret names and environments that need the operator, for example `nuu-track/CLERK_SECRET_KEY (dev), shared/SENTRY_DSN (preview)` | When a blocker starts. Set it to `none` when the blocker is gone. |

```sh
flint orbh session set phase secrets-blocked
flint orbh session set blockers "nuu-track/CLERK_SECRET_KEY (dev): no value in the store"
```

### Phase Values

| Phase | Meaning |
|---|---|
| `secrets-setup` | You write `secrets.toml`, `.gitignore`, and the missing values ([[dev-sk-nsec-setup_project]]). |
| `secrets-run` | You run `secrets pull` and then a program ([[dev-sk-nsec-run_app]]). |
| `secrets-diagnose` | You run `secrets doctor` and act on it ([[dev-sk-nsec-diagnose]]). |
| `secrets-plan` | You run `secrets plan` and `secrets push` ([[dev-sk-nsec-plan_push]]). |
| `secrets-blocked` | You wait for the operator: a value that only the operator has, a key that an admin adds, the approval of a push of `prod`, a decision (a removed ref, a move outside the task, a removal with no reason in the task, an identity problem with no clear remedy, a scan finding), the notice before a store migration, a step that shows a vault text on a screen, or an operator fix. |

## Result Delivery

- **A subagent** puts each blocker in its result for the dispatcher. Only a root or a manager session contacts the operator. End the turn with:
  ```sh
  flint orbh session return --finish "<result: what is done, and the request of request_value>"
  ```
- **A headless root session** sends the request to the operator. Then it ends the turn with `--await`, because it expects the answer of the operator:
  ```sh
  flint orbh approval request "<title>" --body "<the request of request_value>"
  flint orbh session return --await "<result: what is done, and the blocker>"
  ```
  The approval request does not end the turn. Only `return` ends it.
- The result has names, environments, commands, and `doctor` lines. It never has a value.
- The result names each write that you ran: the store writes, the key and identity changes, and the pushes, with the names, the environments, the groups, the recipients, and the commit or the platform.
- A leak goes first in the result, with the variable, the secret name, the environment, and the place.

## Situations

| Situation | Use |
|---|---|
| Run an app, a test, or a script with its secrets | [[dev-sk-nsec-run_app]]: `secrets pull --check`, `secrets pull` when the block is not current, then the normal command |
| `secrets pull` stops on a managed name outside the block, or on another refusal | [[dev-sk-nsec-run_app]] (step 7). Return with the blocker for a managed name outside the block, a broken block, a tracked `.env.local`, or a link |
| A project has no `secrets.toml`, or a variable has no entry | [[dev-sk-nsec-setup_project]] |
| This machine has no key or no store yet (a new team or a new machine) | `secrets setup --print`, then [[dev-knw-nsec-setup]]: run the command of each `todo` step. Return with a blocker for the steps that need a person (a value that only the operator has, a recipient that an admin adds) |
| `secrets` fails, or access is not correct | [[dev-sk-nsec-diagnose]] |
| A value or a key is missing | [[dev-sk-nsec-request_value]]: make the value with a pipe, or pipe it from the program that gives it. Return with the blocker for a value that only the operator has |
| A command or `doctor` reports an identity problem | Stop the work that needs the key. [[dev-sk-nsec-diagnose]] (step 6): apply a clear remedy of the CLI and report it; else return with the blocker |
| A missing ref says `moved to …` or `removed on …` | [[dev-sk-nsec-diagnose]] (step 7): fix a moved ref. Return with the blocker for a removed ref with no answer in the task |
| A task needs a password, a login, or another text from the vault | [[dev-sk-nsec-request_value]] (step 5): pipe it into the program that reads it, with masking. Return with the blocker for a step that shows it on a screen |
| Prepare or do a push to Vercel, Convex, or Railway | [[dev-sk-nsec-plan_push]]: plan, then push `dev` or `preview`. A push of `prod` needs an approval of the operator that your prompt relays; else return with the plan as a blocker |
| A command stops with `This store has format 1` (`STORE_FORMAT`), or `doctor` shows `fail  store format 1 …` | The store needs the migration. When the task asks for it: [[dev-sk-nsec-migrate_v2]] with the guide [[dev-knw-nsec-migrate_v2]], the backup first. Without a relayed notice to the operator, stop before the apply and return with the blocker. Else report that the store needs the migration |
