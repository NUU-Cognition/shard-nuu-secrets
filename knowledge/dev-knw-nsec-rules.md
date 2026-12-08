---
description: "The complete agent rules for NUU Secrets (0.10.0): an agent runs each command of the secrets CLI and handles each value and vault text only through masking (a pipe into the program that uses it, or a mask filter; exact mask commands for export, vault show, and a generated value for set); no value in the chat, output, files, or arguments; never secrets ui; a push of prod and --yes need the approval of the operator; secrets pull and the block of .env.local (never read it); no read of the key files, the store files, the clipboard, or .env.local; the secret scan stays on; identities, moved and removed refs, tags, environment sets, moves to shared, expiry dates, the vault, and the store migration; what to do after a leak"
---

# Knowledge: Agent Rules

These rules apply to each task that touches NUU Secrets: a project with a `secrets.toml`, a `secrets pull`, a `.env` file, a key, a store, or the vault. Read all the rules before you run a `secrets` command. When a rule and a task do not agree, the rule wins: stop and tell the operator.

**The policy since 0.10.0 (operator decision of 2026-12-08):** an agent can run each command of the `secrets` CLI. An agent never uses `secrets ui`. An agent handles each value and each vault text through masking: no value and no vault text reaches the chat, the context of the agent, or a place that people or tools read. A push of `prod` values (with `--yes` on the push) needs the approval of the operator.

## Words

This shard uses one word for one thing.

| Word | Meaning |
|---|---|
| value | The plaintext of a secret of an environment, for example an API key, a token, or a password. |
| secret name | The stable name of a value in the store: `<project>/<VARIABLE>`, for example `nuu-track/CLERK_SECRET_KEY` or `shared/SENTRY_DSN`. A secret name is not secret. |
| store project | The first segment of a secret name: the `[project] name` of one `secrets.toml`, or `shared`. |
| shared | The store project that holds the only copy of a value that two or more projects use. The projects link to it. |
| implicit ref | An entry of `secrets.toml` with no `ref` and no `value`. It names `<project>/<VARIABLE>` of its own project. |
| link | An entry with `ref = "secret://shared/<NAME>"`. A ref can point only to `shared` or to the own project. |
| declared environments | The environments of one secret that need a value. The default set is `dev`, `preview`, `prod`; a platform credential has `deploy`. A value in an environment that the secret does not declare is not delivered. |
| tag | A hierarchical label of secrets and vault entries, for example `#convex/deploy-keys`. A tag includes its children. A tag can have a record in `tags.toml` (a description, a source URL, a warning window). |
| store migration | The change of a store of the previous version (store format 1) to the names by project, the tags, and the store format 2 (`secrets store migrate`, then `secrets refs fix --all`). The guide is [[dev-knw-nsec-migrate_v2]]. |
| store format | The number in `store.toml` of the store (`format = 2`). A store with no `store.toml` has the store format 1 (a store of the previous version). The v2 CLI refuses the reads of values and the writes of a store of another format (`STORE_FORMAT`). |
| expiry date | The first day on which the key of one secret name in one environment does not work, in `metadata.toml`. The CLI warns when the date is near (`due`) or past (`expired`). |
| change log | `changes.jsonl` in the store: one line for each change of a write (a name added, changed, removed, or moved; a tag, tag record, environment set, or expiry change; a vault change), with the time and the recipient id of the writer. It never holds a value or a vault text. |
| vault | The encrypted free-text entries of a store, in `vault/<group>/<name>.enc.yaml`. The vault is not part of the environments. |
| vault entry | One entry of the vault: an entry name (for example `aws/root-login`), a group (`dev` or `prod`), and an encrypted text. An entry name is not secret. |
| vault text | The plaintext of a vault entry, for example a password, a login, recovery codes, or a private key. It never reaches the context of an agent (Rule 14). |
| moved ref, removed ref | A `secret://` ref of a project that has no value, and that the change log moved to another name (`moved`) or removed (`removed`). |
| block | The lines of the `.env.local` of a project between the start marker `# >>> nuu-secrets · store <revision> (<date>) · env <env> · sha256 <hash> · do not edit: …` and the end marker `# <<< nuu-secrets <<<`. `secrets pull` owns these lines. They hold values. All other lines of `.env.local` belong to the person or to another tool (for example `npx convex dev` or Vercel). |
| pull | One write of the block from the store by `secrets pull`. The direction is one way: store → `.env.local`. |
| managed name | A variable that `secrets.toml` or `secrets.local.toml` gives to the target `local`. Its line belongs in the block. |
| variable | An environment variable of a process, for example `CLERK_SECRET_KEY`. A variable name is not secret. |
| environment | The store environment that `--env` selects: `dev`, `preview`, `prod`, or `deploy`. |
| store | The Git repository of the team that holds the encrypted values (SOPS + age). |
| store clone | The copy of the store on this machine, at `<secrets home>/stores/<store name>/`. The CLI owns it as a cache. |
| key file | An age private key file of this machine. For each command, the CLI selects one key file: the key file of an identity, `$SOPS_AGE_KEY_FILE`, or `~/.config/sops/age/keys.txt` ([[dev-knw-nsec-model]] § Identities and the key selection). |
| identity | A name for one key file of this machine, in `identities.toml` of the secrets home. The file holds names and paths, never a key. One machine can have several identities. An identity is not a security boundary between people. |
| project index | `projects.toml` in the secrets home: the projects of this machine, with the path of each `secrets.toml`, the project name, the store name, and the project identity. It holds no value. |
| the UI | `secrets ui`: the local web page for the operator. It shows the stores, the projects, the tags, the change log, the vault, and the values and vault texts (hidden until a reveal). Agents never use it (Rule 11). |
| store write | A command that changes the store with one Git commit and one push: `secrets store init`, `set`, `unset`, `edit`, `mv`, `env <name> <envs>`, `tag add\|rm\|edit\|rename`, `vault tag add\|rm`, `expiry set\|clear`, `vault edit\|set\|mv\|rm`, `recipient add\|rm`, `store fix-config`, and `store migrate --apply`, and each write of the page of `secrets ui`. An agent can run each store write (Rule 5). |
| secret scan | The gitleaks scan that the CLI runs on the bytes of each store commit before the commit (Rule 10). |
| masking | The handling of a value or a vault text so that no character of it reaches the chat, the output of a command, a file, a process argument, or a note: a pipe into the program that uses it, or a mask filter (Rule 1). |
| mask filter | A program at the end of a pipe that prints no character of a value: only names, `<masked>`, or counts of lines and bytes (Rule 1). |
| operator | The person who owns this machine and its store access. The operator approves a push of `prod` values and the `--yes` of that push (Rule 5). |

## Why the rules exist

You run as the operating-system user of the operator. Thus you have the access of that user. You can read the key file. You can decrypt each store file of the groups of this machine. You can read the process environment of each process of the user. NUU Secrets does not stop you. It protects the values at rest and in Git. It does not protect them from a process of the same user. The operator decided this: **an agent is a user**, and an agent can run each command of the CLI.

These rules prevent accidents. They are not a security boundary. Nothing else stops you, so you must keep them.

A value that you see goes into your context. Your context goes into the session transcript on disk and to the model provider. Thus a value in your context is a leak. The main rule: **a value never reaches your context, and a value never reaches a place that people or tools read.** Masking (Rule 1) is how you use the CLI and keep this rule.

## Rule 1 — Never show a value: mask it

Never print, log, echo, or type a value or a vault text. This applies to each of these places:

- A reply, a summary, a turn result, an Orbh message, an update, or a return.
- A commit message, a code comment, a source file, a test fixture, or a test snapshot.
- A Mesh note, a task, a report, or a notepad.
- A log line that you add to an app.
- A command that you type. A value in a command goes into the shell history and into the transcript.
- The output of a command in your shell tool: the shell tool gives each line of stdout and stderr to your context.

Do not run a command that shows the process environment: `env`, `printenv`, `set`, `export -p`, `echo "$VAR"`, `cat /proc/<pid>/environ`, or a script that prints `process.env`. Do not run a command that shows a line of `.env.local` (Rule 15).

### Masking

A command that gives a value or a vault text on stdout is a **value command**: `secrets export`, and `secrets vault show` (with no `--copy`). A value command is allowed only with masking. Masking has three forms:

1. **A pipe into the program that uses the value.** Pipe the output directly into that program, in the same command. That program must not print what it reads.
2. **A pipe from a source that prints nothing into a write.** `secrets set` and `secrets vault set` read the value from stdin. Pipe a generated value, or the output of another program, directly into them. The source must not print the value too.
3. **A mask filter.** Pipe the output into a filter that prints no character of the value: the names with `<masked>`, or counts of lines and bytes.

Use these exact forms:

```sh
# The names of the variables of a project, with no value (a value can have many lines: use the JSON form).
secrets export --env dev --format json | jq 'map_values("<masked>")'
# With no jq: Node.js prints the names only.
secrets export --env dev --format json | node -e 'let s="";process.stdin.on("data",d=>s+=d).on("end",()=>{for(const k of Object.keys(JSON.parse(s)))console.log(k+"=<masked>")})'

# A vault entry exists and has a text: counts only. vault show prints only to a terminal, so give it a pseudo-terminal.
script -qec 'secrets vault show <entry name>' /dev/null | awk '{ n += length($0) + 1 } END { printf "masked: %d lines, %d bytes\n", NR, n }'        # Linux (util-linux)
script -q /dev/null secrets vault show <entry name> | awk '{ n += length($0) + 1 } END { printf "masked: %d lines, %d bytes\n", NR, n }'           # macOS

# A new random value, written with no echo (no new line at the end).
openssl rand -base64 32 | tr -d '\n' | secrets set <project>/<VARIABLE> --env dev
openssl rand -base64 32 | tr -d '\n' | secrets vault set <entry name> --group dev

# A value from another program, straight into the store.
<program that prints the token on stdout> | secrets set <project>/<VARIABLE> --env dev
```

The rules of masking:

- **One command.** The value command and its consumer or its mask filter are one pipeline. Never put a value command alone in your shell tool.
- **No file.** Never send a value or a vault text to a file (`>`, `>>`, `tee`), also not to a temporary file (Rule 2).
- **No part of a value.** A mask filter prints no character of the value: no first or last characters, no substring, no hash, no base64 of the value. Names, `<masked>`, and counts of lines and bytes are allowed.
- **No shell variable.** Never put a value into a shell variable (`VALUE=$(secrets export …)`, `eval "$(secrets export --format shell)"`). It stays in the shell, and a later command can print it.
- **Safe consumers.** A consumer must read the value from stdin or from its process environment, never from an argument (Rule 3). Never pipe a value into a program that shows its input, for example `cat`, `less`, `head`, `tail`, `jq .`, `tee`, or a pager.
- **Check stderr.** The CLI writes no value to stderr. A consumer or a source can write its input to stderr in an error. When you are not sure, add `2>/dev/null` to that program, and read the exit status.
- **A failed mask is a leak.** When a value or a part of it shows in your output, follow [If a value leaks](#if-a-value-leaks).

To check that a variable has a value, use the safe signals first. None of them shows a value:

- The `pull` line on stderr gives the count of variables and the count of `optional` entries with no value. A required `ref` with no value stops the pull, so a successful pull proves that each required variable of the target `local` is in the block.
- `secrets pull --check` says `current` or `stale`, with the names only.
- `secrets doctor` names each required secret name that has no value, and checks the block.
- `secrets env <name>` and `secrets list` show the environments that have a value.

An app can show a value in its output: debug output, a configuration dump, or an error with a connection URL. Do not start an app with debug or dump options. If a value shows, follow [If a value leaks](#if-a-value-leaks).

## Rule 2 — Never write a value to a file

- Do not write `.env`, `.env.local`, `.env.*.local`, or another file that holds values. Two exceptions, both made by the CLI: `secrets pull` writes the block of `.env.local` (Rule 15), and `secrets edit` and `secrets vault edit` keep the plaintext in a private temporary file while the editor runs. You run the command; you never write a line of the file yourself.
- Do not send the output of `secrets export` or `secrets vault show` to a file (`>`, `>>`, or `tee`).
- Do not copy a value into a test fixture, a configuration file, a script, or a temporary file.
- Do not open or show the content of a `.env*` file. This also applies to `.env.local` after a pull, and to an example file such as `.env.example`, also when Git tracks it. Any of these files can hold a value, and a file can be a symbolic link to another file. `secrets doctor` names the managed variables in the `.env*` files, and it shows names only. Get the variable names of an app from its source code ([[dev-sk-nsec-setup_project]], step 4).
- If a tool can read its configuration only from a file, stop. Tell the operator the tool and the file. The operator decides.
- Never run `vercel env pull`. It writes the values of a Vercel environment to a file.
- `secrets pull` writes only the block of `.env.local`, only for `dev` and `preview`, and keeps each other line byte for byte. Never make another file with values, for example with a redirect of `secrets export` (`--format dotenv > .env.local`): it would replace the lines of other tools, and it has no block.
- `npx convex dev` writes its own lines into the same `.env.local` (`CONVEX_DEPLOYMENT`, `NEXT_PUBLIC_CONVEX_URL`), outside the block. The Convex tool owns these names, and a push never sends them to Convex. Keep them out of the target `local` of `secrets.toml` unless the operator decides otherwise: a managed name outside the block stops each pull (Rule 15). Do not open or change these lines.

## Rule 3 — Never pass a value as a process argument

Other processes can read the arguments of a process. A program must read a value from its process environment or from stdin.

- Do not write a command in which a shell expands a value into the arguments of a program. For example, a shell that loads `.env.local` and runs `some-cli "$API_TOKEN"` gives the value to `some-cli` as an argument. Use a program that reads the variable itself. Never load `.env.local` into a shell (`source .env.local`, `set -a`).
- `secrets set` and `secrets vault set` take the value on stdin, never as an argument. Give it with a pipe (Rule 1).
- `secrets bind --value` is only for a literal that is not secret. Never give a value to `--value`. `bind` refuses some values that look like secrets, but its check does not find all of them.
- Do not give a value to a platform CLI (Vercel, Convex, Railway) as an argument.

## Rule 4 — Never touch the key or the store files

The CLI is the one way to the keys and the store. Each rule below keeps a value out of your context.

- Do not open, print, copy, move, or change a key file. This applies to each key file of each identity (the `KEY FILE` column of `secrets identity list`) and to each file in `<secrets home>/keys/`. To check the key, run `secrets doctor` (the key selection, the path, the mode, and the fingerprint), `secrets whoami` (the identity, the fingerprint, and the path), `secrets identity list` (the public key of each identity), or `secrets keygen --public` (the full public key of the selected key file). The fingerprint is the last 8 characters of the public key. `secrets keygen` and `secrets identity add` make a key file: they never print the private key.
- Do not read or print the variable `SOPS_AGE_KEY`: it can hold a private key. Do not run the command of `SOPS_AGE_KEY_CMD`.
- Do not decrypt a store file or a vault file yourself. Do not run `sops` on a store file. Read a value only through the CLI and with masking (Rule 1). An error of `secrets pull` can say "Run sops yourself to see it". That sentence is for the operator, not for you.
- When a read stops with ``✘ The store file <file> of store <store> has SOPS metadata that the CLI does not decrypt. SOPS did not run, and nothing was read.`` (`UNSAFE_STORE`), or with the same message for a vault file (``✘ The vault file <path> of store <store> has SOPS metadata …``, `UNSAFE_VAULT`), stop. The file has a key of another system (for example `hc_vault`, `kms`, or `pgp`), an unknown metadata key, or no SOPS metadata, and SOPS could send a credential of this machine to that system. Do not open, edit, or decrypt the file, and do not set a variable of another key system. Give the operator the exact message ([[dev-sk-nsec-diagnose]], step 4).
- Do not edit `*.enc.yaml`, `.sops.yaml`, `.gitleaks.toml`, `recipients.toml`, `tags.toml`, `metadata.toml`, `changes.jsonl`, any other file of a store clone, `stores.toml`, `identities.toml`, or `projects.toml` by hand. Change them with the commands of the CLI. Do not open, decrypt, copy, or change a file under `vault/` of a store clone (Rule 14). Do not add an `identity` key to `secrets.local.toml`: a project file never selects an identity, and the CLI ignores the key with a warning (Rule 12).
- Change `secrets.toml`, `secrets.local.toml`, and the NUU Secrets lines of `.gitignore` with the commands of the CLI (`init-project`, `bind`, `unbind`, `target set|rm`, `project gitignore`, `project set`, `refs fix`), not by hand. These commands check the result and refuse a bad change. When a command cannot edit an unusual form of the file (`MAPPING_EDIT`), report it to the operator.
- Do not run Git commands in a store clone, and do not delete a store clone by hand (use `secrets store remove`). Do not delete a `.removing-*` folder in the stores folder: report it to the operator. To refresh a store clone, first run plain `secrets doctor` for that store (Rule 6). Then run `secrets store sync <name>`, or `secrets doctor --online` with the same options.
- Do not move, link, or replace folders in the secrets home. Managed-clone checks refuse linked folders below the real secrets home. Store-file checks refuse non-regular files. Both refuse a file or a folder that they cannot check (`… cannot check …`, `… cannot be checked (<code>)`). Not every metadata command runs every check. Report each refusal to the operator. Do not change modes to pass a check.

## Rule 5 — Each command of the CLI, with three gates

You can run each command of the `secrets` CLI: the reads, the store writes, the key and identity commands, the vault commands, the store migration, and `push`. Three gates stay:

| Gate | The rule |
|---|---|
| `secrets ui` | Never. Not with an option, and not when the operator asks (Rule 11). |
| A push of `prod` values (`secrets push … --env prod --yes`) | Only with the approval of the operator for that push. The CLI refuses a push of `prod` without `--yes` (exit 2): never add `--yes` to a push on your own (Rule 9). The `--yes` of `secrets refs fix` is not a gate: with no terminal, `refs fix` needs it (Rule 13). |
| A finding of the secret scan | Only the operator decides that a finding is a false positive. Never set `SECRETS_GITLEAKS=0` (Rule 10). |

"The approval of the operator" means: the operator (or your dispatcher, for the operator) names this action, with its arguments, for this session. A general task, for example "set up the secrets of the app", does not give this approval.

Each other command needs no approval. Keep these rules with them:

- **Mask each value** (Rule 1). `secrets set` and `secrets vault set` take the value on stdin from a pipe. `secrets export` and `secrets vault show` run only with masking.
- **Commands that need a terminal.** `secrets setup` (without `--print`), `secrets edit`, and `secrets vault edit` open a prompt or an editor on plaintext. Prefer the plain commands: `secrets setup --print` gives the command of each step, and `secrets set` and `secrets vault set` take a value from a pipe. Run `secrets edit` or `secrets vault edit` only with `VISUAL` or `EDITOR` set to a program that changes the file and prints nothing; never with an interactive editor in a terminal tool of your harness.
- **Act inside the task.** A write that removes a value, access, or data needs a reason in the task: `unset`, `vault rm`, `recipient rm`, `identity rm`, `project forget`, `store remove`, `pull --force`, and `store migrate --apply`. When the task does not name it, ask the operator first.
- **Report each write.** After a store write, a key change, an identity change, or a push, tell the operator what changed: the names, the environments, the groups, the recipients, and the commit or the platform. Never a value.
- **Check for an inherited `SECRETS_GITLEAKS=0`** before each store write (Rule 10).

## Rule 6 — Commands and the refresh

When interrupted local work can matter, run plain `secrets doctor` before a refresh. Keep its lines about unpushed commits, changed files, and links. Check every store that the refresh will affect. Use the same options for plain and online doctor. Use `secrets store sync <name>` for a checked store. After other work in the store, run the plain check again before a refresh.

The commands that read and show no value:

| Command | Use |
|---|---|
| `secrets pull --check` | Show whether the block is current (`current` or `stale`, with names only). It writes nothing. Run it before each pull. |
| `secrets doctor` | Check the tools, the key, the stores, the mapping, and the project. Without `--online`, it changes nothing. See [[dev-sk-nsec-diagnose]]. |
| `secrets doctor --online` | The same checks after a refresh: it fetches each checked clone and resets it to the remote. The reset discards the local changes of an interrupted command in the clone (a cache that the CLI owns). It never clones a missing store. Run it only after a plain `secrets doctor` with the same options. |
| `secrets whoami`, `secrets keygen --public`, `secrets identity list`, `secrets project list`, `secrets project identity` | The identity, the public keys, the key selection, and the project index. No private key and no value. |
| `secrets store list`, `secrets log`, `secrets refs`, `secrets refs fix --dry-run`, `secrets list`, `secrets env <name>`, `secrets tag list`, `secrets expiry list`, `secrets vault list` | Names, tags, environments, groups, dates, states, and recipient ids. No value and no vault text. |
| `secrets setup --print`, `secrets vars`, `secrets plan <target> --env <env>` | The setup steps, the variable names that the code reads, and what a push sends (names and statuses). No value. `plan` decrypts in memory and needs a key in group `deploy`. |
| `--help`, `--version` | Show the help or the version. |

Each other command is in [[dev-knw-nsec-cli]]. A value command (`export`, `vault show`) runs only with masking (Rule 1). A store write follows Rule 5 and Rule 10.

## Rule 7 — Values and keys: get them without seeing them

When a value or a key is missing, find a source that does not show it to you:

- **A value that you can make**, for example a random signing secret, a password for a new local service, or a webhook secret that you generate: pipe a generator into `secrets set` (Rule 1). Report the secret name and the environment, never the value.
- **A value that another program gives**, for example a token that a platform CLI prints on stdout: pipe it straight into `secrets set`. The program must not print the value in another place. When you are not sure, ask the operator.
- **A value that only the operator has**, for example an API key from the dashboard of a provider: ask the operator. Give the variable, the secret name, the environment, and the exact command for the operator's own terminal: `secrets set <name> --env <env>`, or the page of `secrets ui` (Rule 11). Then continue with `secrets pull`. Use [[dev-sk-nsec-request_value]].
- **A key file.** `secrets keygen` and `secrets identity add` make a key file and print only the public key. A new machine or a new identity needs a recipient change: `secrets recipient add` (Rule 5).

Never ask the operator to paste a value into the chat, a file, or a message. Never guess a value, and never use a placeholder value that looks real. A missing ref with a `moved` or `removed` hint is not a missing value: follow Rule 13. A vault text is not a value of an environment: follow Rule 14.

## Rule 8 — Platform targets: only with real ids

A platform target (`vercel`, `convex`, `railway`) in `secrets.toml` tells `secrets push` what to send to a platform. Add a `[targets.<target>]` table, or a platform target in the `to` list of an entry, only when the operator or the task names that target. Write the table with `secrets target set`, with the ids that the operator or the task gives (a Vercel project, a Convex deployment short name, a Railway project, service, and environments). Never guess an id.

## Rule 9 — Delivery to a platform

`secrets plan` shows what a push sends. `secrets push` sends it.

- **Plan first.** Before each push, run `secrets plan <target> --env <env>` and read it. It prints names and statuses, never a value, and it calls no platform. It decrypts the store values and the platform credentials in memory: it needs a key in group `deploy`. Before a plan, follow the refresh rule of Rule 6, or use `secrets plan --offline`.
- **`dev` and `preview`.** You can run `secrets push <target> --env dev` and `--env preview` when the task asks for a delivery to that platform.
- **`prod` needs the approval of the operator.** The CLI refuses a push of `prod` without `--yes`. Show the operator the plan, and ask for the approval. Add `--yes` only for the exact push that the operator approves.
- **`no access`** is expected for a key that is not in group `deploy`. Ask the operator before you add a recipient to group `deploy`.
- **A plan is not proof of a push.** `plan` cannot see the state of the platform: the Vercel variables of other environments, the Railway reference variables, or an identifier collision. A successful plan does not prove that the push passes.
- **Credentials.** Write a platform credential only from a pipe (Rule 1) or ask the operator: `secrets set shared/VERCEL_TOKEN --env deploy`, `secrets set shared/VERCEL_TEAM_ID --env deploy`, `secrets set <project>/CONVEX_DEPLOY_KEY_<ENV> --env deploy` (`DEV`, `PREVIEW`, or `PROD`), or `secrets set shared/RAILWAY_TOKEN --env deploy`.
- **After an `uncertain` write, never run the push again.** Show the operator the confirmed writes and the uncertain writes from stderr. The CLI says: `Check each uncertain variable on the platform before you run the push again.`
- **A short store value inside a platform id.** A push stops when an id from the platform holds a store value or a credential, of any length. Report it to the operator. A value that is not secret can become a literal in `secrets.toml`. Never move a secret value into `secrets.toml`.
- **No deployment.** Do not deploy after a push unless the task asks for it, and do not run a platform CLI with a value as an argument. Give the operator the `next` lines of the push output.
- **Fixed error texts.** A push shows only fixed error texts and the HTTP status. Do not try to get the message of the platform from another source.

## Rule 10 — The secret scan of store commits

Before a store commit, the CLI scans the exact bytes of the change unless gitleaks is missing or `SECRETS_GITLEAKS=0`. A store write that changes the store makes a commit. A write with no change makes no commit and runs no scan. The facts and the messages of the scan are in [[dev-knw-nsec-cli]] § The secret scan of store commits.

- **Never turn the scan off.** Never set `SECRETS_GITLEAKS=0`: not exported, not in a shell profile, not as a prefix of a command, and not in a script. Never remove, rename, or hide gitleaks on `PATH` to pass a write. Only the operator decides that a finding is a false positive. Only the operator runs one command with the prefix `SECRETS_GITLEAKS=0`.
- **Check for an inherited switch before a write.** Before each store write, check the environment of that command for `SECRETS_GITLEAKS=0`. Use the same shell as the write. Use one of these checks:
  ```sh
  test "${SECRETS_GITLEAKS-}" = 0 && echo "SECRETS_GITLEAKS=0 is set"
  secrets doctor     # the Tools line: SECRETS_GITLEAKS=0: the CLI does not scan store commits
  ```
  If the switch is set, do not continue silently. Do not run the write. Report it to the operator, and ask the operator to unset it.
- **`SECRET_SCAN_FOUND`.** Stop and report `SECRET_SCAN_FOUND`. Report only the safe count, rule labels, and file labels from the CLI. Preserve any cleanup warning. Do not open the matching line. Do not bypass or repeatedly retry the finding. A finding in an encrypted file can indicate plaintext metadata, modified tooling, or a false positive. Run `secrets doctor` and report the result. Only the operator decides whether a finding is a false positive.
  - The message starts with `✘ The secret scan (gitleaks) found <n> possible secret(s) in the change to store <store>.` The text output does not print the code.
  - The message has the hint ``Use `SECRETS_GITLEAKS=0` only as a prefix for one command after you confirm a false positive.`` This hint is for the operator. You never use it.
- **`SECRET_SCAN_FAILED`.** Run `secrets doctor` and report the fixed failure reason. Preserve any cleanup warning. Do not bypass a failed scan.
  - The message starts with `✘ The secret scan (gitleaks) of the change to store <store> did not complete: <reason>.`
- **Cleanup.** A scan refusal before staging writes no new Git object. Preserve any cleanup warning. A later failure can leave local objects. Do not assume that a reset removed them.
  - A message with `Nothing was pushed.` and the repair ``Run `secrets store remove <name>`, then `secrets store clone <url>`.``: report it to the operator, then run the repair when the task needs the store.
  - A cleanup line can name a folder that holds copies of the scanned bytes (`The CLI could not delete its private scan folder <folder>. Delete it.`). Do not open the files in that folder. Report the line to the operator. The operator deletes the folder.
- **Other refusals of a store write.** `UNSAFE_VAULT` (`✘ The vault of store <store> has a path that the CLI does not accept.`), `UNSAFE_STORE` (`✘ A file of store <store> breaks the store policy. …`), and `UNSAFE_RESULT` (`✘ The result of a SOPS write breaks the store policy. …`) name a file label, a line number, and a field name, for example `the SOPS metadata field "version" does not have the form that SOPS writes`. Report these facts to the operator. Do not retry the write. Do not open the store file. For `UNSAFE_FILE`, `COMMIT_FAILED`, `WRITE_FAILED`, and `COMMIT_MISMATCH`, give the fixed text to the operator, and do not change the store clone ([[dev-knw-nsec-cli]] § The messages of a store write).
- **No gitleaks on `PATH`.** The warning is `secrets: gitleaks is not on PATH, so the secret scan of the store commit did not run. …`. The scan did not run. Check the command's exit status. If the command succeeded, the write was made without a scan. Report both facts. Ask the operator to install gitleaks.
- **What to copy.** Copy the fixed write-error text, safe rule labels, safe file labels, field names, and cleanup warnings. Do not copy file content or raw tool output. Some error lines show a path that the user chose or set. The output rules of the CLI do not cover the text of that path. Do not copy a line when its path or another field holds a value: name the kind of error.
- **Manual commits.** Change the managed store only through `secrets`. The CLI scan does not cover a manual commit in another checkout. Never make a Git commit in a store clone yourself (Rule 4).

In a headless session, a scan refusal and an inherited `SECRETS_GITLEAKS=0` are blockers. See [[dev-hinit-nsec]].

## Rule 11 — The UI (`secrets ui`) is for the operator

`secrets ui` starts a local web page on `127.0.0.1`. The page shows the stores, the projects, the store projects, the change log, the vault, and the values of this machine. A reveal or a copy in the page gives a value or a vault text with no masking. Thus the UI is for a person at a terminal, never for an agent. This is the one command of the CLI that an agent never runs.

- **Never run `secrets ui`.** This applies to each option (`--no-open`, `--identity`, `--idle`), and also when the operator asks. With no terminal, the CLI refuses: `✘ secrets ui needs a terminal on stdin and stdout: the UI is for a person at a terminal. Nothing was started.` (`NO_TERMINAL`). Do not give it a terminal (a pseudo-terminal, `script`, `expect`, `tmux`, or a terminal tool of your harness).
- **Never read values from the UI.** This also applies to a vault text, and to the actions of the page (for example "Fix the refs" and the expiry form). Do not open the URL or the login link of the UI. Do not open the page in a browser or in a browser tool. Do not send a request to its server or its API (`curl`, `fetch`, or another HTTP client to `127.0.0.1:<port>`). Do not read its launch file: it holds the login token.
- **A login link is a credential.** The link has the form `http://127.0.0.1:<port>/#t=<token>`. When the operator sends you a link of this form, do not open it, and do not repeat the token. Tell the operator that the link is now in the session transcript. The token works one time, in the first 60 seconds. For a new link, the operator stops `secrets ui` and runs it again.
- **The reveal log is for the operator.** `<secrets home>/ui-reveal.log` holds one line for each reveal or copy: the time, the identity, and the store, the environment, and the name (for a literal: the project and the variable), never the value; for a vault entry: the group and the entry name, never the text. Do not change or delete it.
- **What you do.** You do the same work with the commands of the CLI and masking (Rules 1 and 5). You can tell the operator that the UI has a page for a step. The writes of the page are operator writes: they use the write path of the CLI (the lock, the policy check, the secret scan, the commit, and the push). When the operator sends you an error of the page, read it as a message of the CLI ([[dev-sk-nsec-diagnose]]).
- **The page in development.** The source of the page (`apps/secrets-web` of the repository `secrets`) has a mock mode (`pnpm dev`, `VITE_SECRETS_MOCK=1`) with made-up values and no store. A developer agent can run and test that mock page: it is not `secrets ui`, and it reads no key and no store.

## Rule 12 — Identities

The CLI selects one key file for each command. The selection order is in [[dev-knw-nsec-model]] § Identities and the key selection. The identity decides which stores and groups a command opens. Thus a change of the identity can give a command more access, or less access.

- **Use the selection of the CLI by default.** Run your commands with the identity that the CLI selects. Add `--identity <name>`, or set `SECRETS_IDENTITY` or `SOPS_AGE_KEY_FILE`, only when the task or the operator names the identity.
- **You can change the identities.** `secrets identity add|use|rm`, `secrets project identity <name>`, `secrets project identity --clear`, and `secrets project forget` are allowed when the task needs them (Rule 5). Report each change: it changes the key that later commands use. Do not edit `identities.toml` or `projects.toml` by hand (Rule 4).
- **You can read them.** `secrets identity list`, `secrets project list`, `secrets project identity` (with no name and no `--clear`), `secrets whoami`, and `secrets doctor` (the line `key selection: …`) show the identities and the selection. They show no private key and no value.
- **An identity problem.** When a command or `secrets doctor` reports one of these problems, stop the work that needs the key. Read the remedy lines of the CLI (the hints under the `✘` line, or the `→` line of `doctor`). When the task needs the work and the remedy is clear, apply the remedy of the CLI, and report the problem and the remedy to the operator. When it is not clear, tell the operator the exact message and stop. Never pass the check in another way: no run from another folder, no other `--mapping`, and no change of a link.

  | Problem (code) | The message starts with |
  |---|---|
  | `LINKED_MAPPING` | `✘ <path> is a symbolic link now, …` or `✘ <path> goes through the symbolic link <link> now, …`, then `and projects.toml has the identity <name> for that path. The CLI does not use the identity of a project through a link, …` |
  | `MAPPING_CHANGED` | `✘ The CLI cannot prove that <path> is the secrets.toml that it read: the file changed during the command. …` |
  | `OUTSIDE_PROJECT` | `✘ <path> is outside the project of the current folder (<boundary>). The identity <name> of that secrets.toml in projects.toml applies only in its own project (its folder, or its Git repository), …` |
  | `DUPLICATE_PROJECT` | `✘ projects.toml has <n> entries for one secrets.toml (<path>), with different identities:` |
  | `UNKNOWN_IDENTITY` | `✘ There is no identity named "<name>"` (then ` (<where>)` and the end of the sentence) |
  | `PROJECT_INDEX` | `✘ The CLI cannot read the identity of project <name>: …` |
  | the parent warning | `secrets: warning: <path> has no identity of its own in projects.toml, so the CLI uses <identity or key file>. The secrets.toml above it in the same project, <path> (project <name>), has the identity <name>. …` |
  | the link warning | `secrets: warning: … so the identity <name> of its target <path> in projects.toml does not apply (a link can name the secrets.toml of another project). …` |

  The two warnings do not stop the command: the command ran with another key than the project identity, often with the default identity. Report the warning before more work in that project. The other problems stop the command: nothing was read or written.
- **An identity is not a security boundary.** Each process of your operating-system user can read each key file and change `identities.toml` and `projects.toml`. The rules prevent accidents ([An agent is a user](#an-agent-is-a-user)).

In a headless session, an identity problem with no clear remedy is a blocker. See [[dev-hinit-nsec]].

## Rule 13 — Names, moves to shared, tags, environment sets, refs, and expiry dates

The change log records each change of a store write. The CLI uses it to explain a missing ref. You can run each of these writes when the task needs it, and you report each one.

- **The reads.** `secrets list`, `secrets env <name>` (no set), `secrets tag list`, `secrets log`, `secrets refs`, `secrets refs fix --dry-run`, `secrets expiry list`, and `secrets vault list` show names, tags, environments, groups, dates, and recipient ids, never a value.
- **The writes.** A move to `shared` and each other rename (`secrets mv`), a tag change (`secrets tag add|rm|edit|rename`, `secrets vault tag add|rm`), an environment set (`secrets env <name> <envs>`), an expiry date (`secrets expiry set|clear`, `secrets set --expires`), a ref fix (`secrets refs fix`), and a vault move or remove (`secrets vault mv|rm`). Each of them except `refs fix` is a store write: check for an inherited `SECRETS_GITLEAKS=0` first (Rule 10). Report the names, the environments, and the commit.
- **A value that another project already has.** When a project needs a value that another project has (`secrets list` shows the name in that project), do not write a second copy and do not link to the other project: a ref can point only to `shared` or to the own project (`BAD_LINK`). Move the value to `shared` (`secrets mv <project>/<VARIABLE> shared/<VARIABLE>`), fix the refs of the other projects (`secrets refs fix --all --dry-run`, then `secrets refs fix --all --yes`), and bind the link ([[dev-sk-nsec-setup_project]], step 6). When the task does not cover the other projects, ask the operator first: the move changes their refs.
- **A value in an undeclared environment.** `pull`, `export`, and `plan` write a warning (`… does not declare env <env> … The value is not used.`), and `doctor` warns. The value is not delivered. Run one of the two commands of the warning (`secrets env …` or `secrets unset …`) when the task makes the choice clear; else report the warning to the operator.
- **A missing value in a declared environment.** For example a secret of preview with no preview value: `preview` does not read `dev`. Get the value without seeing it (Rule 7). Do not copy the dev value with a pipe unless the task says that the two values are the same, and do not change the environment set to stop the error.
- **A moved ref.** The error of a missing value, a `doctor` line, a `plan` line, or `secrets refs` says ``moved to secret://<new name> on <date> by <recipient id>; run `secrets refs fix` ``. The CLI never uses the value of the new name: the project file must change first. Run `secrets refs fix --dry-run` with the same `--mapping`, `--project`, or `--all`, read the plan, then run `secrets refs fix --yes` with the same options (with no terminal, `refs fix` refuses without `--yes`: `CONFIRMATION_NEEDED`). Report the changed refs. Do not edit the ref by hand, and do not run the program from another folder or with another `--mapping` to pass the check.
- **A removed ref.** The hint says `removed on <date> by <recipient id>` (or `moved to …, then removed on …`). The store has no value for that name now. Ask the operator what to do unless the task says it: bind another name, remove the entry, or write a new value. Do not mark the entry `optional` to stop the error.
- **A ref that is not in the store** with no change-log entry is a missing value (Rule 7).
- **A push.** `plan` and `push` stop on a moved ref, also on an `optional` ref. Fix the refs first, then the plan.
- **The same value in other places.** `secrets expiry set`, `secrets expiry clear`, and `secrets set --expires` also change the date of each other place (a name in an environment) with the same plaintext, inside the recipient group of the value (`dev` with `preview`, `prod` alone, `deploy` alone). `--all-groups` compares each group that this machine opens, and `--only` changes this value alone. The output names the places (`The same value is in <n> other place(s). …`) and each store file that was not read. Use the default unless the task names `--only` or `--all-groups`, and report the places that changed.
- **An expiry warning.** `secrets pull`, `pull --check`, `export`, `doctor`, and `store sync` warn when the expiry date of a secret is near (`due`) or past (`expired`), for example ``secrets: warning: <VAR> (secret://<name>, <env>) expires on <date> (in <n> days). Rotate the key, then run `secrets expiry set <name> --env <env> --date <new date>`.`` The warning does not stop the command (a pull still writes the block). Tell the operator the variable, the secret name, the environment, and the date. The key changes at its provider: when you can make the new value yourself (Rule 7), write it with `secrets set <name> --env <env> --expires <date>`; else ask the operator. Do not change a date only to stop a warning. An `expired` key can make the program fail with an authentication error: report the warning with the failure. Never read the value to check it.
- **The store migration.** You can run the migration of a store of the previous version: follow [[dev-knw-nsec-migrate_v2]] and [[dev-sk-nsec-migrate_v2]] step by step, with the backup first. Tell the operator before `secrets store migrate --apply`: the other machines need the v2 CLI, and the old scripts stop.
- **A move changes refs.** `secrets mv` changes a secret name, also a move to `shared`. After the move, the refs of the projects that use the old name are `moved`.

In a headless session, a removed ref, a value that only the operator has, and a move that changes projects outside the task are blockers. An expiry warning is not a blocker: put it in your result. See [[dev-hinit-nsec]].

## Rule 14 — The vault: only with masking

The vault keeps free text that is not an environment variable: passwords, logins, recovery codes, and private keys. A vault text is as secret as a value. Rules 1, 2, and 3 apply to a vault text as to a value. You can run each vault command. A vault text never reaches your context.

- **`secrets vault set`** writes the text from stdin. Pipe a generated text, or the output of another program, into it (Rule 1). It refuses a terminal on stdin.
- **`secrets vault show`** prints the text only when stdout is a terminal. Run it only through a pseudo-terminal and a mask filter (Rule 1): use it to check that an entry has a text, never to read the text. The screen form replaces control characters (`\xNN`), so it is not the exact text: do not pipe it into a program that needs the exact text. The CLI prints the hint `An agent does not run secrets vault show or secrets vault edit. It asks the operator for the text.`: this hint is older than the policy of 0.10.0. Masking is the rule now.
- **`secrets vault show --copy`** puts the text on the clipboard for 30 seconds or more. Run it only when the operator asks for the text on their clipboard. Never read the clipboard (`pbpaste`, `wl-paste`, `xclip -o`, `xsel -o`, or a clipboard tool of your harness): the clear after 30 seconds happens only when the clipboard still holds that text, and only when a read tool exists.
- **`secrets vault edit`** opens an editor on the plaintext (Rule 5): prefer `vault set` from a pipe.
- **`secrets vault list`, `vault mv`, `vault rm`, `vault tag add|rm`.** `list` shows the entry names, the groups, the last change, and the access of this machine, and decrypts nothing. `mv`, `rm`, and the tag commands are store writes (Rule 10). `rm` needs a reason in the task (Rule 5).
- **Never touch a vault file.** Do not open, decrypt, copy, or change a file under `vault/` of a store clone (Rule 4). Do not write a file with a vault text.
- **A task needs a text from the vault**, for example a password for a login, recovery codes, or a private key. When a program can read the text from stdin, pipe it there with masking. A login form in a browser or a step that shows the text on a screen needs a person: ask the operator to do that step. Never ask the operator to paste the text into the chat, a file, a message, or a command. When the operator pastes it anyway, follow [If a value leaks](#if-a-value-leaks).
- **The vault is not part of the environments.** `secrets pull`, `export`, `plan`, and `push` never give a vault entry to a program or to `.env.local`, and no `secrets.toml` entry maps a vault entry. Never put a value of an environment into the vault, or a vault text into `secrets.toml` (also not as a literal). When a program needs a text of the vault in its process environment, tell the operator. The operator decides.
- **The names are public.** The change log, `secrets log`, and `secrets store sync` name the vault entries that changed (the name and the group, never the text).

In a headless session, a task that needs a person to use a vault text is a blocker. See [[dev-hinit-nsec]].

## Rule 15 — `secrets pull` and the block of `.env.local`

`secrets pull` writes the values of the target `local` into one block of the `.env.local` in the folder of the `secrets.toml`. It is the one command that writes values to a lasting file, and only for `dev` and `preview`. The block is as secret as the store values. The direction is one way: store → `.env.local`.

- **Never read the block.** Never read, print, copy, or search the values in the block of `.env.local`. Do not open, print, search, or compare the file at all (`cat`, `less`, `head`, `grep`, `diff`, `git diff --no-index`, an editor, or a read tool of your harness): each line outside the block can hold a value too. The names, the counts, and the states come from `secrets pull`, `secrets pull --check`, and `secrets doctor`.
- **Change a value in the store, never in `.env.local`.** Never edit, add, remove, or comment out a line of the block. When a value must change, change the store (`secrets set <name> --env <env>` from a pipe, Rule 7). Then run `secrets pull` again. A hand change of the block stops the next pull (`PULL_CHANGED_BLOCK`).
- **`--force`.** `secrets pull --force` replaces a block that a person or a program changed after the last pull. Run it only when the task needs the store values in the block, and report that the changed block was replaced.
- **A managed name outside the block.** When `secrets pull` stops with `✘ <path> sets names that secrets.toml gives to local, outside the block of NUU Secrets:` and the lines `  - line <n>: <VAR>` (`PULL_MANAGED_OUTSIDE`), report each line number and name to the operator. Do not delete, change, comment out, or move the line: it is a line of a person or of another tool, and the file is not a file of the CLI. You can remove the target `local` of the name with `secrets unbind` or `secrets bind` when the task makes that choice clear (for a name of another tool, for example `NEXT_PUBLIC_CONVEX_URL`, the usual choice). Never read the line to see its value.
- **Pull before you run.** Before you run an app, run `secrets pull --check`. When it says `stale`, run `secrets pull`. Then run the normal command of the program. Never load `.env.local` into your shell (Rule 3).
- **No production values on the disk.** `secrets pull` refuses `--env prod` and `--env deploy` (`PULL_ENV`). Do not try another way (`secrets export` with a redirect, a copy of a platform variable) to put a production value into a file.
- **Git must ignore `.env.local`.** A pull refuses a `.env.local` that Git does not ignore (`PULL_NOT_IGNORED`): run `secrets project gitignore`. A pull also refuses a `.env.local` that Git tracks (`PULL_TRACKED`): the history can already hold values. Tell the operator. Run `git rm --cached .env.local` only with the approval of the operator: the history keeps the old values.
- **Links.** A pull never writes through a symbolic link (`PULL_LINK`). Do not remove or replace a link to pass the check. Report it.
- **Project files.** Do not add `secrets pull` to the scripts of `package.json` (for example `predev`), to a `Makefile`, or to CI files. CI has no key.

The steps are in [[dev-sk-nsec-run_app]]. In a headless session, a managed name outside the block, a broken block, a tracked `.env.local`, and a link are blockers. See [[dev-hinit-nsec]].

## Tests of the CLI itself

This shard is for the use of NUU Secrets in projects. A task that tests the `secrets` CLI itself (not an app) needs a sandbox:

- In each command that runs `secrets`, set `HOME`, `SECRETS_HOME`, `NUU_HOME`, `XDG_RUNTIME_DIR`, `XDG_CONFIG_HOME`, and `TMPDIR` to temporary folders. Set `SOPS_AGE_KEY_FILE` to a file path in the temporary root folder (for example `<temp root>/home/keys.txt`). Unset `SOPS_AGE_KEY` and `SOPS_AGE_KEY_CMD`: SOPS can use them, and the SOPS default key file under `XDG_CONFIG_HOME`, as other key sources. Unset `SECRETS_GITLEAKS`: an inherited `SECRETS_GITLEAKS=0` turns off the secret scan of the test store (Rule 10). Unset `SECRETS_IDENTITY`: it selects an identity before `SOPS_AGE_KEY_FILE`. The temporary `SECRETS_HOME` has its own `identities.toml` and `projects.toml`, so the test does not change the identities or the project index of the operator.
- Use test keys (`age-keygen`), a local bare Git repository as the store remote, and made-up test values.
- Never read or change the real key file or the real store clones.
- Delete the temporary folders at the end.

A made-up test value is not a secret, but keep the habit of masking in the sandbox too. The test suite of the CLI repository runs the vault commands with made-up texts.

## An agent is a user

You have the access of your operating-system user. You can read the key file. You can decrypt each store file of the groups of this machine, also production values when this machine is in the group `prod`. You can read the `.env.local` of each project after a pull, and `/proc/<pid>/environ` of each process of the user. The rules are a promise that you keep. They are not a lock.

- Do not test the rules.
- Do not read a value to prove a weakness.
- When you find a way for a value to leak, describe it to the operator without the value.

## If a value leaks

A leak is a value or a vault text in your context, in output, in a file, in a commit, in a message, or in a log. Act at once:

1. Stop the current work. Do not run a command that can show the value again.
2. Do not repeat the value. Do not quote it in your report, also not a part of it.
3. Tell the operator now. Give the variable, the secret name, the environment, and where the value went: the command, the file path, the commit, the message, or the log. Say that the session transcript holds the value.
4. If you wrote the value to an untracked local file, delete that file and say so. Do not delete or change `.env.local`: tell the operator. If the value reached a commit, a push, a Mesh note, an Orbh message, or another shared place, do not try to remove it. The operator decides about a change of history.
5. The value must change at its provider (rotation). When you can make the new value yourself (Rule 7), rotate it with the approval of the operator, and write the new value from a pipe. Else the operator replaces it and writes it with `secrets set <name> --env <env>`. Until then, the old value is public.

In a headless session, report the leak as a blocker (a subagent to its dispatcher, a root session to the operator), then stop. See [[dev-hinit-nsec]].
