---
description: "Plan and do a push to a platform (Vercel, Convex, Railway): run secrets plan, act on its statuses and errors (also a moved ref), write the missing credentials from a pipe or request the ones that only the operator has, run the push of dev and preview when the task asks for the delivery, and run a push of prod only with --yes and the approval of the operator for that push; never add --yes on your own; report each push"
---

> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.

Run `flint shard start nsec` if you haven't already.

# Skill: Plan a Push to a Platform

Deliver the variables of one environment to a platform. You run `secrets plan`. You run `secrets push` for `dev` and `preview` when the task asks for the delivery. A push of `prod` needs `--yes` and the approval of the operator for that push. No value goes through your context.

# Input

- The target: `vercel`, `convex`, or `railway`
- The environment: `dev`, `preview`, or `prod`
- The project folder (it has `secrets.toml` with the `[targets.<target>]` table, or a parent folder has it)
- (Optional) Network state: offline or online
- (For `prod`) The approval of the operator for this push

# Actions

1. **Read the rules.** You read [[dev-knw-nsec-rules]], also Rule 5, Rule 8, and Rule 9. You can run `secrets push <target> --env dev` and `--env preview` when the task asks for a delivery to that platform. A push of `prod` needs `--yes`. Add `--yes` only for the exact push that the operator approves. Never add `--yes` on your own.
2. **Check the mapping.** The mapping needs the `[targets.<target>]` table ([[dev-knw-nsec-model]] § The target tables).
   - When the table is missing, `plan` stops with `✘ <path> has no [targets.<target>] table.` Report it. Do not add the table unless the operator or the task gives its content.
   - When a command stops with `✘ <path> is not valid:` and a `targets.…` problem, use [[dev-sk-nsec-diagnose]]. A table that is not valid stops every command of the project.
3. **Keep the refresh rule.** `plan` without `--offline` refreshes the store clone (fetch and reset). When interrupted local work can matter, first run plain `secrets doctor --env <env>` with the same mapping and store options, and keep its lines about unpushed commits, changed files, and links. Or use `secrets plan … --offline`: it makes no network call and clones nothing. With no clone, `--offline` stops.
4. **Run the plan.** In the project folder, run:
   ```sh
   secrets plan <target> --env <env>
   ```
   - Add `--json` to include all error texts. It prints one JSON object and no values.
   - Never use `--env deploy`: the CLI refuses it.
5. **Read the plan.**
   - `target …`: check the project and the platform environment (Vercel `dev → development`, `preview → preview`, `prod → production`; Railway from the `environments` table).
   - `key …` lines: act on each status.

     | Status | Action |
     |---|---|
     | `ok` | Nothing. |
     | `not set` (optional credential, for example `shared/VERCEL_TEAM_ID`) | Nothing. Without a team id, the requests go to the personal account of the token. |
     | `missing`, `empty` | Write the credential from a pipe, or request it from the operator (step 7). |
     | `not valid` | Run `secrets plan <target> --env <env> --offline --json` with the same mapping and store options. Give the operator the matching text from `errors`. For example: a Convex key of the wrong type (`prod:` is only for `prod`; `dev:` is for `dev` and `preview`), a Convex key with no type, or a team id that is not `team_…`. Do not move a key to another name to pass the check. |
     | `no access` | The CLI cannot read `deploy.enc.yaml`: the reason can be absent deploy membership or a decrypt error. Report the fixed reason. Do not infer membership from this status alone. It is not a permission to add access: ask the operator before you add a recipient to group `deploy` ([[dev-knw-nsec-rules]] § Rule 9). |

   - `set <VAR> ← <name>` or `← literal`: the push sends this variable. `remove <VAR> ← <name> (…)`: the push removes the variable from the platform (it deletes the variable there). A plan has a `remove` line in two cases: an `optional` entry with no value or an empty value (`(empty, optional)`), and an entry whose secret does not declare the environment (`(not declared in env <env> …)`, see below). On Railway, a removal has the note `Railway can start a deployment for a removal`. A removal needs a reason in the task ([[dev-knw-nsec-rules]] § Rule 5): when the task does not explain a `remove` line, ask the operator before the push.
   - `error …` lines:
     - ``<VAR> ← <name>: no value in env <env>: moved to secret://<new name> on …; run `secrets refs fix` ``: the change log moved the name. This error comes also for an `optional` entry: a push never removes the variable of the platform because a secret has a new name. Do not write a value. Use [[dev-sk-nsec-diagnose]] (step 7): `secrets refs fix --dry-run`, then `secrets refs fix`. Then run the plan again;
     - a required `ref` with no value or an empty value: get the value with [[dev-sk-nsec-request_value]] (a pipe into `secrets set <name> --env <env>`, or the operator for a value that only the operator has). When the line has the hint `removed on …`, ask the operator what to do unless the task says it ([[dev-knw-nsec-rules]] § Rule 13);
     - an empty literal: report it. Change it with `secrets bind` only when the task gives the literal (a literal is not secret);
     - `targets.railway.environments has no entry for env <env>: …`: report it. Write the entry with `secrets target set` only with the Railway environment that the operator or the task gives (Rule 8);
     - `this machine cannot open deploy.enc.yaml: …`: see `no access` above.
   - A variable whose secret does not declare the environment gets a `remove` line: `remove <VAR> ← <name> (not declared in env <env> (the environments of <name>: …))`, with `; its value in env <env> is not used` when the store file has a value. It is not an error. **The push removes this variable from the platform** when the platform has it. Name each such variable in your report, with the reason. When the platform needs the variable, change the set before the push (`secrets env <name> <envs>`, [[dev-knw-nsec-rules]] § Rule 13) when the task makes the choice clear; else ask the operator. Then run the plan again.
   - The last line is `<n> variables · <m> errors`. With an error, the exit status is 1, and a push would send nothing.
6. **Know what the plan cannot see.** `plan` calls no platform. A successful plan does not prove that the push passes:
   - Vercel: a variable of the same name that covers the environment and also another environment or a custom environment stops the whole push.
   - Railway: a reference variable (`${{…}}`) is `skipped`; the store value does not go to Railway.
   - Any target: a store value or a credential of any length inside an id of the platform stops the push ([[dev-knw-nsec-cli]] § Known limits, item 10).
7. **Write or request the credentials.** A credential is a value. Write it only from a pipe (Rule 1 and Rule 9): for example a token that a platform CLI prints on stdout, piped straight into `secrets set`. Check for an inherited `SECRETS_GITLEAKS=0` before the write (Rule 10). A credential from the dashboard of a platform is a value that only the operator has: request it in the shape of [[dev-sk-nsec-request_value]] (step 3), with the environment `deploy`:

   | Target | Command | The value |
   |---|---|---|
   | `vercel` | `secrets set shared/VERCEL_TOKEN --env deploy` | A Vercel access token. |
   | `vercel` | `secrets set shared/VERCEL_TEAM_ID --env deploy` | The team id `team_…` (optional). |
   | `convex` | `secrets set <project>/CONVEX_DEPLOY_KEY_<ENV> --env deploy` (`DEV`, `PREVIEW`, or `PROD`; `<project>` is the `[project] name`) | A typed deploy key of the deployment of that environment: `prod:…` for `prod`, `dev:…` for `dev` and `preview`. |
   | `railway` | `secrets set shared/RAILWAY_TOKEN --env deploy` | A Railway account token or workspace token, not a project token. |

   Only a machine in group `deploy` can open `deploy.enc.yaml`. Report each credential that you wrote: the secret name and the environment, never the value.
8. **Run the push, or ask for the approval of a push of `prod`.** When the plan has no error:
   - **`dev` or `preview`.** When the task asks for the delivery, run the push in the project folder:
     ```sh
     secrets push <target> --env <env>
     ```
   - **`prod`.** Without the approval of the operator for this push, write this request. Do not add `--yes`:

     ```text
     Delivery of <project> to <target>, env prod.
     Plan (secrets plan <target> --env prod): <n> variables · 0 errors.
       set: <VAR>, <VAR>, …
       remove: <VAR> (<the reason: empty, optional; or not declared in env prod>), … (or: none)
     Each `remove` variable is deleted on the platform by the push.
     The plan cannot see the platform state (shared Vercel variables, Railway reference variables, identifier collisions).

     A push to production needs your approval for this push. When you approve, I run in the project folder:
       secrets plan <target> --env prod
       secrets push <target> --env prod --yes
     Or run these two commands in your own terminal, and send me the push output (names only).
     ```

     After the approval, run the plan again. When it is the same as the plan that the operator approved, run `secrets push <target> --env prod --yes`. When it is different, ask again.
9. **Read the push output.**
   - `✘ secrets push <target> --env prod changes production. … Nothing was read or sent.` with `Next: secrets plan <target> --env prod` and `With the approval of the operator, run the push again with --yes.` (exit 2): the push sent nothing. Ask the operator for the approval of this push (step 8). Add `--yes` only after that approval.
   - `set`, `removed`, `unchanged`: done. `skipped <VAR> (reference variable)`: Railway keeps its reference; the store value is not on Railway.
   - `failed <VAR> (<reason>)`: the platform refused the write, or the push did not send it. The reason is a fixed text. Do not try to get the message of the platform from another source. Give the operator the line and stderr.
   - `uncertain <VAR> (<reason>; the platform can have the change)`, with `secrets: Check each uncertain variable on the platform before you run the push again.`: never run the push again. Show the operator the confirmed writes and the uncertain writes from stderr. The operator checks each uncertain variable on the platform first.
   - `… from the platform holds the value of <VAR> (a value that is not secret can be a literal in secrets.toml)` or `… holds the credential <name>`: the push stopped before that request. Report it to the operator. A value that is not secret can become a literal. Never move a secret value into `secrets.toml`.
   - A shared Vercel variable: the operator changes it in Vercel.
10. **After the push.** Report the push: the target, the environment, the platform environment, and the names of each `set`, `removed`, `unchanged`, `skipped`, `failed`, and `uncertain` line. Give the operator the `next` and `note` lines. Do not deploy unless the task asks for it.
    - Vercel: `preview` and `production` read the new values only after a new deployment (`vercel deploy --prod` or `vercel deploy`). `development` needs no deployment. Never run `vercel env pull`: it writes a file with values.
    - Convex: the deployment reads the new values at once.
    - Railway: set variables are saved with no deployment. `Railway can start a deployment for a removal`. Tell the operator that a deployment of the service must run with the new values.
11. **Headless session.** Put the plan result and the push result in your result ([[dev-hinit-nsec]] § Result Delivery). A push of `prod` with no approval of the operator that your prompt relays is a blocker: put the plan and the request of step 8 in it.

# Output

- The plan result: names, statuses, and errors, never a value
- Each credential that you wrote from a pipe (names and environments), and one request to the operator for each credential that only the operator has
- For `dev` and `preview`: the push, and a report of its result (names only)
- For `prod`: the push with `--yes` only after the approval of the operator for that push; else the request of step 8
- No value in your output, a file, or a command argument
