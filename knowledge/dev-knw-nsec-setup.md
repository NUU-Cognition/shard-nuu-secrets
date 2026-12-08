---
description: "The setup of NUU Secrets (the policy of 0.10.0): who does each step (an agent runs each step with the commands of the CLI and masking; the operator installs the CLI, gives the values that only the operator has, compares a key fingerprint through a second channel, keeps the paper recovery key, and uses secrets ui), the install, Git access, secrets setup --print and the guided setup secrets setup, a new store for a new team, a new machine for a store, a project, identities (the least access as the default), the project index, moves to shared, tags, environment sets, expiry dates, the change log and the ref fix, the vault (with masking: vault set from a pipe, vault show through a mask filter), the local web page secrets ui (operator only, never an agent), and the accepted store URL forms"
---

# Knowledge: The Setup for an Operator

Use this file when an operator sets up NUU Secrets: a new team (a new store), a new machine for a store of the team, or a new project. Each step of the setup is a command of the CLI. No step needs a hand edit of a file. You can run each step with the commands of the CLI and masking ([[dev-knw-nsec-rules]] § Rule 5). These parts stay with the operator: the install of the CLI and the tools, a value that only the operator has, the check of a key fingerprint through a second channel, the paper copy of the recovery key, and `secrets ui`. Report each write, key change, and identity change to the operator.

## Who does what

| Step | Who | Commands |
|---|---|---|
| Install the CLI and the tools | Operator | `npm install -g @nuucognition/secrets-cli@0.4.0-beta.0`; SOPS, age, Git, gitleaks |
| The guided setup | Operator (an agent runs `secrets setup --print` and the command of each step) | `secrets setup` (on a terminal; it asks for values at hidden prompts) |
| Show the state of the setup | Agent or operator | `secrets setup --print` (changes nothing) |
| The key of this machine | Agent or operator | `secrets keygen` (it prints the public key only) |
| The recovery key and a new store | Agent or operator, when the task asks for a new store. The operator keeps the paper copy of the recovery key. | `secrets keygen --out <file>`, `secrets store init <url> --recovery <age-public-key>` |
| Add a machine to a store | Agent or operator on a machine that is a recipient (a store admin), after a person compared the fingerprint through a second channel | `secrets recipient add "<id>" <age-public-key> --groups <groups>` |
| Clone a store | Agent or operator | `secrets store clone <url>` |
| The mapping of a project | Agent or operator | `secrets init-project`, `secrets vars`, `secrets bind`, `secrets unbind`, `secrets project gitignore` |
| The platform targets | Agent with the ids from the operator or the task | `secrets target set`, `secrets target rm` |
| The store URL of a project | Agent with the URL from the operator or the task | `secrets project set --store <url>` |
| The values | Agent with masking (a pipe from a generator or from another program); the operator for a value that only the operator has | `<program> \| secrets set <name> --env <env>`; the operator: `secrets set <name> --env <env>` on a terminal, or the page of `secrets ui` |
| The identities of this machine | Agent or operator (report each change; `identity rm` needs a reason in the task) | `secrets identity add\|use\|rm`, `secrets project identity <name>` (or `--clear`) |
| Show the identities and the project index | Agent or operator | `secrets identity list`, `secrets project list`, `secrets project identity` |
| Add the projects of a folder to the project index | Agent or operator | `secrets project add <folder>` (first with `--dry-run`), or "Add projects from a folder" in the page of `secrets ui` (operator) |
| Remove a project from the project index | Agent or operator (a reason in the task) | `secrets project forget <name\|path>` |
| Show the names by project, the environment sets, the tags, the change log, the refs, the expiry dates, and the vault entry names | Agent or operator | `secrets list`, `secrets env <name>`, `secrets tag list`, `secrets log`, `secrets refs`, `secrets refs fix --dry-run`, `secrets expiry list`, `secrets vault list` |
| Rename a secret, move a value to `shared`, change the tags or the environment sets, set the expiry dates | Agent or operator (report each write; ask the operator first when a move changes projects outside the task) | `secrets mv`, `secrets tag add\|rm\|edit\|rename`, `secrets vault tag add\|rm`, `secrets env <name> <envs>`, `secrets expiry set\|clear`, `secrets set … --expires <date>` |
| Migrate a store of the previous version | Agent or operator: the backup first, and a message to the operator before the apply. The operator installs the CLI on each machine. | The guide: [[dev-knw-nsec-migrate_v2]]. Update the CLI on each machine first. |
| Fix the moved refs of the projects | Agent or operator (`--dry-run` first) | `secrets refs fix` |
| Read and write the vault | Agent with masking; the operator | `secrets vault set` from a pipe, `secrets vault show` through a pseudo-terminal and a mask filter (counts only), `secrets vault edit`; the operator also has the Vault view of `secrets ui` |
| Rename, move, or remove a vault entry | Agent or operator (`vault rm` needs a reason in the task) | `secrets vault mv\|rm` |
| The local web page | Operator only (never an agent) | `secrets ui` |
| Check | Agent or operator | `secrets doctor` |

## Before the setup

- **The CLI.** `npm install -g @nuucognition/secrets-cli@0.4.0-beta.0` gives the command `secrets`. A machine with `0.3.0-beta.0` or older has no `secrets pull`: update it first. It needs Node.js 24 or later. See [[dev-knw-nsec-cli]] § Install.
- **The tools.** SOPS 3.11 or later, `age` and `age-keygen`, and Git are necessary. gitleaks is optional, but without it the CLI does not scan store commits (Rule 10). `secrets doctor` and step 1 of `secrets setup` check each tool and give its install command.
- **Git access.** The CLI uses Git for the store repository. The machine needs Git access to that repository: an SSH key that the Git host accepts, or a Git credential helper for HTTPS. Never put a credential in a store URL. The CLI refuses an HTTPS URL with user information and an SSH URL with a password.
- **The repository of a new store.** The CLI does not make the repository. The operator makes an empty private repository on the Git host first (no README, no first commit).

## The guided setup: `secrets setup`

`secrets setup` makes keys, makes stores, and writes values. It needs a terminal on stdin and stdout, and it asks for values at hidden prompts. Without a terminal, it stops with `✘ secrets setup needs a terminal on stdin and stdout. Nothing was changed.` and `Next: secrets setup --print`. An agent runs `secrets setup --print`, then the command of each step: a value goes to `secrets set` from a pipe, never through a prompt that the agent types ([[dev-knw-nsec-rules]] § Rules 1 and 5). The operator can run `secrets setup` in their own terminal.

It has 8 steps. Each step checks the state first and skips a step that is done. A second run continues where the first run stopped.

1. **Tools.** The tool lines of `doctor`. A missing required tool, or SOPS older than 3.11, stops the setup.
2. **Key.** The key file of this machine, or a new key (as `secrets keygen`).
3. **Store.** The store that `secrets.toml` names, or one of: a new store, join a store of the team, or a store that is already on this machine.
4. **Project.** `secrets.toml` in the current folder, and the `.gitignore` lines.
5. **Targets.** Vercel, Convex, Railway, or none, with their fields.
6. **Variables.** The names that the code reads (as `secrets vars`). For each name: a store name, a literal (a hidden prompt; the secret check runs first), or skip. Then the targets and `optional`.
7. **Values.** For each store name with no dev value: enter the dev or the prod value now (a hidden prompt, as `secrets set`), or skip.
8. **Check.** Plain `secrets doctor`, then the next commands.

Facts:

- **Exit status.** The setup ends with the exit status of the final `doctor`. Thus the setup exits 1 while a check fails, for example while a required prod value is missing. That is not a failure of the setup. Read the `→` lines of `doctor`.
- **Stops.** The setup stops (exit 1) on a safety refusal (for example `UNSAFE_CLONE`), on a store URL that holds a credential or that the CLI cannot classify (`BAD_STORE_URL`), on a store mismatch (`STORE_MISMATCH`: the values step writes only to the store that `secrets.toml` names), and when this machine is not a recipient yet (`NOT_RECIPIENT`). Ctrl-C at a prompt stops with exit 130. Each write is atomic: a stop leaves no half-written file.
- **No value in output.** The setup never shows a value or a private key. A refused literal is never shown.

## `secrets setup --print` (agents can run it)

`secrets setup --print` changes nothing, takes no lock, and makes no network call. It reads the cached clones as plain `doctor` does. When this machine is in group `dev` of a cached clone, it decrypts `dev.enc.yaml` in memory to find the store names with no dev value (names only). It always exits 0.

Output:

```text
secrets setup --print: the state of each step. Nothing was changed.
1. tools      done  sops 3.13.3, age 1.3.2, age-keygen 1.3.2, git 2.56.0, gitleaks …
2. key        todo  no age key file at <path>
     $ secrets keygen
3. store      todo  <path>/secrets.toml names the store <url>; this machine has no clone of it
       send the id and the public key to a store admin; compare the fingerprint through a second channel; the admin runs:
     $ secrets recipient add "<id>" <age-public-key> --groups dev
…
setup: 3 done, 4 todo. Run `secrets setup` on a terminal for the guided setup.
```

- Each step line is `<n>. <title>  <state>  <text>`. The titles are `tools`, `key`, `store`, `project`, `targets`, `variables`, `values`, `check`. The states are `done`, `todo`, `skip`, `wait`.
- A line `     $ <command>` is a command for that step. A line with more indent and no `$` is a note.
- Read the commands of each `todo` step, and run them in order with the rules of [[dev-knw-nsec-rules]]: the gates of Rule 5, and a value only from a pipe (Rule 1). Give the operator each part that stays with the operator: a value that only the operator has, the check of a fingerprint through a second channel, and the install of a tool.

## A new store (a new team)

Do this one time for each team, when the task asks for a new store. An agent or the operator runs the commands. With `secrets setup`, step 3 "a new store" does the same steps.

1. The key of this machine: `secrets keygen`. It prints the id, the public key, and the fingerprint.
2. The paper recovery key:
   ```sh
   secrets keygen --out ~/team-secrets-recovery-key.txt
   ```
   - The file is a private key. Put it in a folder that is not in a Git work tree. `secrets setup` refuses a path below a `.git` entry.
   - The operator prints the file, keeps the paper in a safe place, and then deletes the file. A deleted file can stay on an SSD or on a copy-on-write file system: the paper is the recovery key. An agent never opens, prints, copies, or deletes the file ([[dev-knw-nsec-rules]] § Rule 4).
   - `secrets setup` writes the file with mode 600, waits until the operator types `yes` (the paper copy exists), and then deletes the file. On `stop`, the file stays, and a second run uses the public key of the same file. It refuses an existing file with a mode other than 600 (`chmod 600 <path>`).
3. An empty private repository on the Git host, for example `git@github.com:my-team/team-secrets.git`.
4. The store:
   ```sh
   secrets store init git@github.com:my-team/team-secrets.git --recovery age1…
   ```
   This machine and the recovery key become recipients of all groups (`dev`, `prod`, `deploy`).
5. The first values: `secrets set <name> --env <env>`. An agent gives the value from a pipe. The operator types a value that only the operator has at the hidden prompt. See [[dev-sk-nsec-request_value]].

## A new machine for a store

The new machine needs its own key. A key never moves between machines.

1. On the new machine (an agent or the operator): `secrets keygen`. Or the operator runs `secrets setup` and picks "join a store of your team": it shows the id, the public key, the fingerprint, and the exact admin command.
2. The operator sends the id and the public key to a store admin. The admin compares the fingerprint (the last 8 characters of the public key) through a second channel, for example a call.
3. After that check, on a machine that is a recipient (the admin, or an agent on that machine):
   ```sh
   secrets recipient add "<id>" <age-public-key> --groups dev
   ```
   Add `prod` or `deploy` only when the task or the operator names the group. Ask the operator before you add a recipient to group `deploy` ([[dev-knw-nsec-rules]] § Rule 9).
4. On the new machine: `secrets store clone <url>`, or let `secrets pull` clone it from `secrets.toml`. `secrets setup` checks again until the admin has added the machine, or stops with `NOT_RECIPIENT` and the hint to run `secrets setup` again later.
5. Check: `secrets whoami` (the groups) and `secrets doctor`.

When you help on the new machine, use the key request of [[dev-sk-nsec-request_value]] (step 4).

## A project

You can do these steps ([[dev-knw-nsec-rules]] § Rules 5 and 6). Use [[dev-sk-nsec-setup_project]]. In short:

```sh
secrets init-project --name <project> --store <url>   # also adds .env* and secrets.local.toml to .gitignore
secrets vars --unmapped                               # the names that the code reads and no mapping has
secrets bind <VAR> --to local                         # one for each variable: the implicit ref <project>/<VAR>
secrets bind <VAR> shared/<NAME> --to local           # a link to a value in shared
secrets target set vercel --project <name-or-id>      # only with the ids from the operator or the task
secrets doctor --env dev
```

Then write the missing values: a value that you can make goes from a pipe into `secrets set`. The operator writes a value that only the operator has, with `secrets set` on their own terminal or in the page of `secrets ui` ([[dev-sk-nsec-request_value]]). Then each person runs `secrets pull` before the dev command (`pnpm dev`): it writes the values into the block of `.env.local` ([[dev-sk-nsec-run_app]]). `secrets setup` and `secrets setup --print` end with `secrets pull` for a project. Do not add `secrets pull` to the scripts of `package.json`: CI has no key.

A project that used the `run` command of an older CLI (in a script, a `Makefile`, a README, or `passThroughEnv` of `turbo.json` for the values) needs these changes after the update to `0.4.0-beta.0`: remove the old prefix from the commands, and use `secrets pull` before the dev command. A dev server reads `.env.local` from the disk, so `passThroughEnv` is not necessary for the values. A name that the mapping gives to `local` and that another tool writes into `.env.local` (for example `NEXT_PUBLIC_CONVEX_URL` from `npx convex dev`) stops each pull: remove `local` from that entry (`secrets bind` or `secrets unbind`) when the task makes that choice clear, else the operator decides. Never change the line: the operator decides about it ([[dev-knw-nsec-rules]] § Rule 15). The changes of project files are a task of the project: make them when the task covers them, else propose them to the operator.

## Identities

An identity is a name for one age key file of this machine ([[dev-knw-nsec-model]] § Identities and the key selection). Use identities when one machine needs more than one key: for example `work` for the store of the team and `client` for the store of a client. With no `identities.toml`, the CLI works as before: `SOPS_AGE_KEY_FILE`, else the default key file. An agent can run each command of this section when the task needs it, and reports each change: an identity change changes the key of the later commands. `identity rm` needs a reason in the task. Use only an identity name that the task or the operator gives ([[dev-knw-nsec-rules]] § Rules 5 and 12).

```sh
secrets identity add work --key ~/.config/sops/age/keys.txt   # an existing key file
secrets identity add client --key ~/.config/sops/age/client.txt
secrets identity add test                 # a new key in <secrets home>/keys/test.txt (mode 600)
secrets identity use work                 # the default identity (or: identity add … --default)
secrets identity list [--json]            # the public key, the key file and its state, the default, the stores and groups, the active line
secrets identity rm test                  # the key file stays: the CLI never deletes a key
secrets project identity client           # the identity of the project of the current folder, on this machine
secrets project identity                  # shows it
secrets project identity --clear          # removes it: the default applies again
secrets pull --identity work             # the identity for one command
```

- **Make the identity with the least access the default.** Then a project identity gives more access only in the projects where you set it. In the other direction, each folder where the project identity does not apply gets the default: a new clone, a project with no identity, and a new `secrets.toml` in a subfolder of a project (for example from a `git pull`). For the last case, the CLI prints one warning, but the command does not stop.
- **A new key of `identity add <name>`** is a new recipient. The CLI prints the admin command (`secrets recipient add "<id>" <age-public-key> --groups dev`). The admin compares the fingerprint through a second channel, as for a new machine ([A new machine for a store](#a-new-machine-for-a-store)).
- **The project identity is a fact of this machine.** It is in `projects.toml`, never in a project file. `secrets project identity <name>` refuses a `secrets.toml` with a symbolic link in its path, a file outside the project of the current folder, and a file that changed during the command. The name must be in `identities.toml`.
- **The variables.** `SECRETS_IDENTITY=<name>` selects an identity for each command of a shell. `SOPS_AGE_KEY_FILE` selects a key file, not an identity, and wins over the project identity and the default. `secrets project identity` and `secrets identity use` print a note when one of them is set in the shell.
- **The checks.** `secrets doctor` shows `key selection: …` (the step that selected the key). `secrets whoami` shows the identity.
- **Limits.** An identity is not a boundary between people: each program of one operating-system user can read each key file of that user. For a boundary, use another operating-system user or another machine. A key file with a passphrase (`age -p`) is not supported: `identity add --key` refuses it. Run `secrets pull` from the real folder of the project, not through a folder link of a cloned repository: the pull does not write through a link.

When a command stops on an identity problem (`LINKED_MAPPING`, `MAPPING_CHANGED`, `OUTSIDE_PROJECT`, `DUPLICATE_PROJECT`, `UNKNOWN_IDENTITY`), the error lines give the remedy: for example `secrets project identity <name> --mapping <path>` (or `--clear`), `secrets project forget <path>`, `--identity <name>` for one command, or a path with no link. Apply the remedy only when it is clear and the task needs it, and report it. Else the operator selects the remedy ([[dev-knw-nsec-rules]] § Rule 12).

## The project index

`projects.toml` in the secrets home lists the projects of this machine ([[dev-knw-nsec-model]] § The project index). Each command that loads a `secrets.toml` records its project. `secrets project add <folder>` adds the projects that no command loaded yet, for example the projects of a monorepo. Nobody edits the file by hand.

```sh
secrets project list [--json]             # NAME, STORE, IDENTITY, SEEN, STATE, PATH
secrets project add ~/code --dry-run      # find each secrets.toml under the folder; write nothing
secrets project add ~/code                # add the projects; writes only projects.toml
secrets project forget my-app             # a project name
secrets project forget ./apps/web         # a path: a secrets.toml or its folder (a word with "/", or that starts with "." or "~")
```

- The states are `ok`, `missing` (the path does not exist), `linked` (the path has a symbolic link: its identity does not apply), and `duplicate` (another entry is for the same file). stderr adds the remedy for each kind.
- `secrets doctor` has a section `Projects (projects.toml)`. It warns for each missing path (`→ when the project is gone, run secrets project forget <path>`) and for each duplicate entry (`→ run secrets project identity <name> --mapping <path> (or --clear): it makes the entries one entry`). It removes nothing.
- `project add` takes a folder or one `secrets.toml`. It follows no symbolic link and does not enter hidden folders, `node_modules`, `dist`, `build`, and other build folders. It stops at 12 folders deep, 50000 folders, 15 seconds, or 1000 files, and adds the files that it found. A new entry has no identity, and a known entry keeps its identity. It prints `added`, `updated`, `known`, or `skipped <reason>` for each file ([[dev-knw-nsec-cli]] § `secrets project add`). An agent can run it.
- `forget` removes all entries of one file. The path of a link removes only the entry of the link, never the entry of its target. When a word is a project name and also a relative path of another entry, `forget` refuses and removes nothing. `forget` needs a reason in the task: an entry can hold the project identity ([[dev-knw-nsec-rules]] § Rule 5).

## Tags, environment sets, expiry dates, and the change log

An agent can run each of these writes when the task needs it, and reports each one: the names, the environments, and the commit ([[dev-knw-nsec-rules]] § Rule 13). Before each store write, check for an inherited `SECRETS_GITLEAKS=0` ([[dev-knw-nsec-rules]] § Rule 10). A move that changes the refs of projects outside the task needs a question to the operator first. The model is in [[dev-knw-nsec-model]] § Store projects and `shared`, § Declared environments, § Tags, § Expiry dates, and § The change log and moved refs.

```sh
secrets list --project shared                                  # the shared secrets and the projects that link to them
secrets mv nuu-track/OPENAI_API_KEY shared/OPENAI_API_KEY      # one copy for many projects: the move to shared
secrets bind OPENAI_API_KEY shared/OPENAI_API_KEY --to local   # then each project links to it
secrets env nuu-track/SENTRY_AUTH_TOKEN                        # show the declared environments
secrets env nuu-track/SENTRY_AUTH_TOKEN dev,prod               # change the set: read it first, remove only what is not needed (no value may stay outside it)
secrets set nuu-track/CLERK_SECRET_KEY --env preview           # preview has its own value: it does not read dev
secrets tag list                                               # the tag tree with the counts and the records
secrets tag add nuu-track/CONVEX_DEPLOY_KEY_PROD convex/deploy-keys
secrets tag edit convex --description "Convex deploy keys" --url https://dashboard.convex.dev --warn-days 30
secrets tag rename convex convex-cloud                         # also each child tag and each record
secrets set shared/OPENAI_API_KEY --env prod --expires 2027-01-31     # a new value and its expiry date in one commit
secrets expiry set shared/OPENAI_API_KEY --env prod --date 2027-01-31 # the date only (--env is required)
secrets expiry set shared/OPENAI_API_KEY --env prod --date +90d       # today plus 90 days
secrets expiry set shared/OPENAI_API_KEY --env prod --date +90d --only   # this value alone
secrets expiry list --due                                      # the secrets that are due or expired
secrets log --tag convex                                       # the change log of a tag, newest first
```

- **A move breaks refs.** After `mv` (also a move to `shared`), the projects that use the old name have moved refs. On each machine, after `secrets store sync`, run `secrets refs --all`, then `secrets refs fix --all --dry-run` and `secrets refs fix --all` (or bind the link). Then commit the changed `secrets.toml` files in each project repository.
- **A ref can point only to `shared` or to the own project.** A value of one project that a second project needs moves to `shared` first. `bind` refuses a name of another project (`BAD_LINK`).
- **Declared environments.** A secret gets a value only in an environment that it declares (`ENV_NOT_DECLARED`). `secrets env <name> <envs>` refuses a set that leaves a value outside it (`ENV_HAS_VALUE`): remove the value first. A value in an undeclared environment is not delivered, and `doctor` warns.
- **The same value in other places.** `expiry set`, `expiry clear`, and `set --expires` also change the date of each other place (a name in an environment) with the same plaintext, inside the recipient group of the value: `dev` with `preview`, `prod` alone, `deploy` alone. The output names each place (`The same value is in <n> other place(s). Each gets the same date:`) and each store file that this machine does not open (`not read: <file> (…). Its values were not compared.`). `--all-groups` also compares the other groups that this machine opens: the commit then shows each member of the store that these places changed together. `--only` changes the one value. `--only` with `--all-groups` is refused. Each other place keeps its own warning window.
- **Rotation.** An expiry warning means: replace the key at its provider, then `secrets set <name> --env <env> --expires <new date>`. A new value does not change the date. The warning window comes from the entry, else from the nearest tag record with `warn-days`, else 14 days.
- **A store of the previous version.** It has lowercase path names and can have the records of its groups by provider. A store of the previous version (no `store.toml`: the store format 1) needs the migration: the guide is [[dev-knw-nsec-migrate_v2]]. An agent can run the migration when the task is the migration: the backup first, and a message to the operator before the apply ([[dev-knw-nsec-rules]] § Rule 13).
- **The page.** The page of `secrets ui` shows the store projects in the side bar, the expiry badges, Activity (the change log), and Health (moved refs, removed refs, due and expired secrets), with "Fix the refs" and the expiry form. It does not show tags yet: use `secrets tag`.

## The vault

The vault keeps free text that is not an environment variable: passwords, logins, recovery codes, private keys ([[dev-knw-nsec-model]] § The vault). An agent can run each vault command, and a vault text never reaches its context: `vault set` from a pipe, `vault show` only through a pseudo-terminal and a mask filter (counts only), and `vault edit` only with an editor program that prints nothing ([[dev-knw-nsec-rules]] § Rules 1 and 14). A step that shows a vault text on a screen, for example a login in a browser, needs the operator.

```sh
secrets vault list                                   # names, groups, the last change, the access
secrets vault edit aws/root-login                    # a new entry in group prod (the default), in your editor (the operator)
secrets vault edit test-accounts/stripe --group dev  # a new entry in group dev
secrets vault set aws/root-login < file              # the text from a file or a pipe, byte for byte (an agent: only from a pipe)
secrets vault show aws/root-login                    # the text, only on a terminal (the operator)
secrets vault show aws/root-login --copy             # the text to the clipboard; no text on the screen (an agent: only when the operator asks)
secrets vault mv aws/root-login aws/root             # rename (add --group dev to move it to the other group)
secrets vault rm aws/root-login                      # Git history keeps the old versions (a reason in the task)

# An agent: a generated text from a pipe, never seen
openssl rand -base64 32 | tr -d '\n' | secrets vault set test-accounts/db-password --group dev
# An agent: the entry has a text, counts only (Linux; on macOS: script -q /dev/null secrets vault show <entry> | awk …)
script -qec 'secrets vault show aws/root-login' /dev/null | awk '{ n += length($0) + 1 } END { printf "masked: %d lines, %d bytes\n", NR, n }'
```

- **Groups.** `dev` or `prod` (default `prod`). Only the machines of the group open the entry. A machine writes only the entries of its own groups.
- **Not an environment.** `secrets pull` never writes a vault entry to `.env.local`. A value that a program reads from its environment goes into the store with `secrets set` and a `ref` entry, not into the vault.
- **The exact bytes.** `vault set` keeps each byte of stdin, also a last line end (`echo pw | secrets vault set x` stores a line end; use `printf '%s' …`, or a file). The text is 1 byte to 64 KiB of UTF-8 with no NUL character (`BAD_VAULT_TEXT`). `vault set` refuses a terminal on stdin: the operator types a text in `vault edit`. A file with the text is plaintext: the operator deletes it after the write (a deleted file can stay on an SSD). An agent never writes a vault text to a file ([[dev-knw-nsec-rules]] § Rule 2).
- **The screen.** `vault show` prints only to a terminal. It shows each control character as `\xNN` and each invisible format character as `\u{XXXX}`, with a line on stderr that counts them: `--copy` gives the exact bytes. An agent gives it a pseudo-terminal only together with a mask filter, and never pipes the screen form into a program that needs the exact text.
- **The clipboard.** An agent runs `--copy` only when the operator asks for the text on the clipboard, and never reads the clipboard ([[dev-knw-nsec-rules]] § Rule 14). `vault show --copy` uses `pbcopy` (macOS), or `wl-copy`, `xclip`, or `xsel` (Linux, only with `WAYLAND_DISPLAY` or `DISPLAY` set). After 30 s, a background process clears the clipboard when it still holds the same text (it keeps only a hash). The copy line ends with `cleared in 30 s`, or with `not cleared` when there is no read tool (`pbpaste`, `wl-paste`, `xclip`, `xsel`).
- **Edit.** `vault edit` saves only when the entry is still the version that the editor showed; else a conflict (exit 3). After each failure, the line `Your new text was not saved.`: copy the text again from its source. An agent prefers `vault set` from a pipe, and runs `vault edit` only with `VISUAL` or `EDITOR` set to a program that changes the file and prints nothing ([[dev-knw-nsec-rules]] § Rule 5).
- **Recipients.** After `secrets recipient rm --rotate`, change each listed vault entry at its service (`rotate  vault/<group>  <name>  (secrets vault edit <name>)`), then save the new text with `secrets vault edit <name>`, or with `secrets vault set <name>` from a pipe.

## The UI: `secrets ui`

`secrets ui` starts a local web page for the operator. The page shows one store at a time: its projects, its store projects, the names of each environment, and the change log. A value stays hidden until the operator reveals it. The page can still change: this section gives only the facts that an agent needs to guide the operator. Agents never run `secrets ui`, also when the operator asks, and never read values from it ([[dev-knw-nsec-rules]] § Rule 11). An agent does the same work with the commands of the CLI and masking. You can tell the operator about the page, for example to set a value that only the operator has.

```sh
secrets ui [--identity <name>] [--no-open] [--idle <minutes>]
```

- **Start.** The operator runs `secrets ui` in a terminal. With no terminal on stdin and stdout, it refuses and starts nothing (`NO_TERMINAL`). The server listens on `127.0.0.1` only, on a random port. The terminal shows one URL: `http://127.0.0.1:<port>/#t=<token>`. Use this `127.0.0.1` URL, not `localhost`: the server accepts no other host name.
- **The login link.** The token works one time, in the first 60 seconds. The CLI opens the browser with a launch file (mode 600), so the token is in no process argument. With `--no-open`, the operator opens the URL. For a new link, the operator stops `secrets ui` and runs it again. The link is a credential: never send it in a chat or a message.
- **The identity.** The login link unlocks the page at once with the identity of `--identity <name>`, else with the one identity of this machine that has a usable key file. With two or more such identities, the page asks for one. The page then reads and writes with the key file of that identity only: no `SOPS_AGE_KEY_FILE`, no `SECRETS_IDENTITY`, and no project identity applies. With no identity on this machine, the page shows its first setup: it makes the first identity (the default) with a new key or an existing key file.
- **The store.** After the unlock, the page shows "Choose a store" when the identity opens two or more stores. With one store, it opens that store.
- **The side bar** of the store: the store switch at the top (the other stores, Sync, and the recipients), Projects (the projects of that store), the store projects (the names grouped by their first segment), and Activity and Health at the bottom. The page has no tag view yet. ⌘K and ⌘P open the palette.
- **Add projects.** When the store has no projects, the side bar shows "Add projects from a folder" (also in the palette). It does the same as `secrets project add <folder>` (an agent can run that command for the operator). It writes only `projects.toml`.
- **The lock.** The page locks after 15 minutes with no request (`--idle <minutes>`, 1 to 1440), and when the operator clicks Lock. A reload, Lock, and the idle lock ask for the click "Unlock". The lock and Quit delete the Undo records of the server.
- **The hidden values.** A list never holds a value. The page shows 8 dots for a hidden value. A reveal gives one value and hides it again after 30 seconds, on blur, and on a change of the selection. Copy works without a reveal, and the page clears the clipboard after 30 seconds when it can. The page compares values ("same as dev") with no reveal. Before each reveal or copy, the server writes one line in `<secrets home>/ui-reveal.log`: the time, the identity, the store, the environment, the name, and show or copy, never the value.
- **The Vault view.** Vault in the side bar of the store opens its entries: a tree by the first part of the name, with the group, and a lock icon for an entry that the identity cannot open. The text stays hidden until Show; it hides again after 30 seconds, on a blur, and at a selection change. Copy puts the text on the clipboard with no reveal and clears it after 30 seconds while the page has focus. Each Show and Copy writes one line in `ui-reveal.log` first (`vault=<group> name=<name>`, never the text). Edit shows the text in a field; Save refuses when another machine changed the entry, and the page keeps the text in the field. Remove needs the typed name of the entry. The lock (idle or Lock) and Quit drop a shown text and a changed text with no question.
- **Writes.** Each write of the page uses the write path of the CLI: the lock, the policy check, the secret scan, the commit, and the push. A write to `prod` or `deploy` needs the typed environment name. An import makes one store commit for each environment. The page changes `secrets.toml`, `secrets.local.toml`, and `.gitignore` with the code of the setup commands; it does not commit the project repository. The terminal shows one line for each write and each sync, with names only.
- **A part of a write.** A write that changes the store and `secrets.toml` (an import with bind, an added variable, the removal of a variable, an Undo) can stop after one part. Then the page shows `Only a part of the change was saved.` (`PARTIAL_WRITE`) and offers "Undo the saved part" for 60 seconds. The terminal line names the store commits that stay and the file. The store commits stay pushed. To remove a variable, the page changes `secrets.toml` first and unsets the store values after it.
- **A flagged store name.** The page cannot unset a store name that the secret detector flags, also not with "Remove the variable". Use `secrets unset <name> --env <env>` in a terminal (an agent or the operator; a reason in the task).
- **Quit.** Ctrl-C in the terminal, Quit in the page, and a closed terminal stop the server.

## Store URL forms

The CLI accepts only these store URL forms:

- The scp form: `git@github.com:my-team/team-secrets.git`, or an SSH host alias: `github-work:my-team/team-secrets.git`.
- `ssh://`, `git+ssh://`, `ssh+git://`, `git://`, `http://`, `https://`, with a host name or a bracketed IPv6 address and an optional port: `ssh://git@host.example:2222/~/team-secrets.git`, `https://host.example/my-team/team-secrets.git`.
- `file:///<path>` and `file://<host>/<path>`.
- A path on this machine, for example `/srv/git/team-secrets.git` (a local bare repository).

Each other text is not a usual form: for example a `?`, a `#`, or a `\` anywhere, more than one `@`, a scheme that is not in the list, a `_` in the host of a URL (an scp alias can have `_`), or an `@` in the path. The CLI never shows such a text. It shows `<a store URL that the CLI cannot show>`. `init-project --store`, `project set --store`, and the URL questions of `secrets setup` refuse it (`BAD_STORE_URL`). Then ask the operator for the URL in a usual form.
