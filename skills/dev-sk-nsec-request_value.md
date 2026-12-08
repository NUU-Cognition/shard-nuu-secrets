---
description: "Get a missing value or key without seeing it: make the value with a generator and a pipe into secrets set, or pipe it from the program that gives it; make a missing key with secrets keygen; ask the operator only for a value that only the operator has (the variable, the secret name, the environment, and the exact command for the operator's own terminal: secrets set, or the page of secrets ui) and for a recipient that an admin adds; pipe a vault text into the program that reads it from stdin, with masking, and ask the operator only for a step that shows the text on a screen; then continue with secrets pull; never a value or a vault text in the chat"
---

> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.

Run `flint shard start nsec` if you haven't already.

# Skill: Request a Value or a Key

Get a missing value or key, or use a vault text, without seeing it. First try a pipe: a generator or another program writes the value straight into `secrets set`. Ask the operator only for a value that only the operator has, for a recipient that an admin adds, or for a step that shows a vault text on a screen. The value or the vault text never reaches your context.

# Input

- The source of the request: the `✘ <n> variable(s) have no value in env <env>` error of `secrets pull`, a `fail` line of `secrets doctor`, a key problem, or a task that needs a text from the vault
- The project: its name and the path of its `secrets.toml`
- The reason: what the value or the key is for

# Actions

1. **Collect the facts.** For each missing value, get these public facts from the error or from `secrets doctor`:
   - the variable (for example `CLERK_SECRET_KEY`);
   - the secret name `<project>/<VARIABLE>` (for example `nuu-track/CLERK_SECRET_KEY`, from `secret://nuu-track/CLERK_SECRET_KEY` or from the implicit ref of the entry `CLERK_SECRET_KEY` in the project `nuu-track`);
   - the environment (`dev`, `preview`, `prod`, or `deploy`);
   - the store URL: the `store` field of `[project]` in `secrets.toml`;
   - the local store name: the `NAME` of the `secrets store list` row whose `URL` is that store URL. The missing-value error also names the store (`… of store <store>`). The `pull` line names a revision, not a store.
2. **Remove what is not necessary.**
   - `preview` does not read `dev`. A secret that declares `preview` needs its own preview value: write it or request it as its own value. Do not copy the dev value with a pipe unless the task says that the two values are the same ([[dev-knw-nsec-rules]] § Rule 13).
   - Write a value only in an environment that the secret declares (`secrets env <name>` shows the set; no key needed). `secrets set` refuses another environment (`ENV_NOT_DECLARED`). When the task needs another set, change it with `secrets env <name> <envs>` (a store write), and report it. Never add an environment that the task does not need.
   - A value that another project has: do not write a second copy. Move it to `shared` ([[dev-sk-nsec-setup_project]], step 6, and [[dev-knw-nsec-rules]] § Rule 13).
   - Write or request `prod` or `deploy` values only when the task needs them.
   - A platform credential is in the environment `deploy`: `shared/VERCEL_TOKEN`, `shared/VERCEL_TEAM_ID`, `<project>/CONVEX_DEPLOY_KEY_DEV`, `…_PREVIEW`, `…_PROD` (a typed deploy key), or `shared/RAILWAY_TOKEN`. Use the table of [[dev-sk-nsec-plan_push]] (step 7).
   - Write or request each secret name one time for each environment, also when two variables use it.
   - A missing ref with a hint `moved to secret://…` or `removed on …` is not a missing value. Do not write a value for it: use [[dev-sk-nsec-diagnose]] (step 7).
3. **Make the value, or write the request for a value.** Sort each missing value ([[dev-knw-nsec-rules]] § Rule 7):
   - **A value that you can make**, for example a random signing secret, a password for a new local service, or a webhook secret that you generate. Pipe a generator into `secrets set`. Use the form and the length that the app needs.
   - **A value that another program gives on stdout**, for example a token that a platform CLI prints. Pipe it straight into `secrets set`. The program must not print the value in another place (stderr, a log, or a file). When you are not sure, ask the operator.
   - **A value that only the operator has**, for example an API key from the dashboard of a provider. Write the request below.

   Before each write, check for an inherited `SECRETS_GITLEAKS=0` in the same shell ([[dev-knw-nsec-rules]] § Rule 10). When it is set, do not write: report it to the operator. Then write the value from a pipe, in one command:

   ```sh
   test "${SECRETS_GITLEAKS-}" = 0 && echo "SECRETS_GITLEAKS=0 is set"
   openssl rand -base64 32 | tr -d '\n' | secrets set <name> --env <env>
   <program that prints the token on stdout> | secrets set <name> --env <env>
   ```

   - Never type the value in a command (`echo <value> | secrets set …`): the value goes into the shell history and the transcript. Never put it into a shell variable or a file ([[dev-knw-nsec-rules]] § Rule 1).
   - A successful `secrets set` prints `set  <name>  env <env>  store <store> @ <revision>`, or `unchanged  …` when the store already has that value. Both exit 0. Neither shows a value. Report the secret name, the environment, and the revision to the operator.
   - Before the commit, `secrets set` runs the secret scan. When it stops with `✘ The secret scan (gitleaks) …`, or prints the warning `secrets: gitleaks is not on PATH, …`, use [[dev-sk-nsec-diagnose]] (step 10).
   - Outside the project folder, add `--store <local store name>` or `--mapping <path>` to the command.

   For a value that only the operator has, use this shape. Put one command for each value:

   ```text
   NUU Secrets needs values that only you can enter.
   Project: <project> (<path of secrets.toml>)
   Why: <one sentence: what the task needs>

   Missing values:
   - <VAR> → <name>, env <env>
   - (one line for each value)

   Use one of these two ways:
   a) In your own terminal, in the project folder, run each command and type the value at the hidden prompt:
        secrets set <name> --env <env>
   b) In your own terminal, run `secrets ui`. Use an identity that opens env <env>, and choose the store <store> when the page asks. Open the project <project>, select env <env>, and set each value in the page. A change to prod or deploy needs the typed environment name.

   Do not send me the values, and do not send me the login link of secrets ui. Tell me when each value is set (secrets set reports "set" or "unchanged").
   If the command stops or warns, report its exit status. Copy the fixed write-error text, safe rule labels, safe file labels, and cleanup warnings. Do not copy file content or raw tool output. Some error lines show a path that you chose or set. Do not send a line if a path or another field contains a value. Instead, tell me which kind of error occurred.
   ```

   - You never run `secrets ui` yourself, and you never open its page or its login link ([[dev-knw-nsec-rules]] § Rule 11). Way (b) is for the operator. The page needs an identity in `identities.toml`: with no identity, the page shows its first setup. Way (a) works on each machine.
   - The page writes with the write path of the CLI: the lock, the policy check, the secret scan, the commit, and the push. It shows a write error with a fixed text. Read the text that the operator sends with [[dev-sk-nsec-diagnose]]. `Only a part of the change was saved.` (`PARTIAL_WRITE`) means that a part of the write stays: the operator decides about "Undo the saved part" (60 seconds). Then run step 8 again. The page cannot unset a store name that the secret detector flags: for that name, use `secrets unset <name> --env <env>` (a removal needs a reason in the task, [[dev-knw-nsec-rules]] § Rule 5).
   - `secrets set` uses the identity that the CLI selects for the operator's shell ([[dev-knw-nsec-model]] § Identities and the key selection). Do not add `--identity` to the command unless the operator names the identity.
   - Outside the project folder, the operator adds `--store <local store name>` or `--mapping <path>` to the command.
   - When plain `secrets doctor` shows `SECRETS_GITLEAKS=0: the CLI does not scan store commits` or `gitleaks is not on PATH: the CLI does not scan store commits`, add that line to the request. Ask the operator to check the command environment in their terminal. If the reported condition also applies there, the write has no secret scan ([[dev-knw-nsec-rules]] § Rule 10).
4. **Make the key, or write the request for a key.** Use this step when `secrets pull` stops with `✘ No usable age key: …`, or when `secrets doctor` says `no age key file at <path>` or `this machine is not a recipient of the store`. Do not use it for `this machine as a recipient: unknown (…)`: that line is not proof of a missing key (see [[dev-sk-nsec-diagnose]]). First collect the public facts yourself:
   - When doctor reports a missing key file and no other key source, run `secrets keygen` yourself (step 1a of the request). It makes the key file and prints the id and the public key. It never prints the private key, and it never replaces an existing key file.
   - When the file exists but cannot be used, use step 1c. Do not replace it with `secrets keygen`.
   - A public-key line from doctor can use another SOPS key source. It does not prove that the CLI key file exists.
   - Run `secrets whoami` to get the id. Run `secrets keygen --public` to get the full public key of the CLI key file. Use step 1b only when that query succeeds.
   - If the query fails while doctor reports another key source, use step 1c. Do not make a new key or infer missing store access from whoami.
   - `keygen --public` prints only the public key. With more identities, stdout has the first one and stderr names the count. Never open the key file, use `--file`, read `SOPS_AGE_KEY`, or run `SOPS_AGE_KEY_CMD`.
   - The store URL and the local store name (step 1).

   ```text
   NUU Secrets cannot open the store <store URL> on this machine.
   Observation: <the ✘ line of secret, or the fail line of secrets doctor>

   1a. Doctor reported a missing key file and no other key source. I made a key with secrets keygen. It printed only the public facts:
         id:         <the id from secrets keygen>
         public key: <the public key from secrets keygen>
   1b. The public-key query succeeded. I did not make a new key. The public facts of this machine:
         id:         <the id from secrets whoami>
         public key: <the line from secrets keygen --public>
   1c. The CLI cannot read a public key from its selected key file. In your own terminal, select your existing age identity file:
         export SOPS_AGE_KEY_FILE="<path of your existing age identity file>"
         secrets keygen --public
       Keep the private key out of the chat. Tell me which key-file setting the agent session must use. Do not continue until the public-key query succeeds in that session.
   2. Send the id and the public key to a store admin. Never send the key file.
      The admin compares the fingerprint (the last 8 characters of the public key) with you through a second channel, for example a call.
   3. The admin confirms the store URL <store URL>. Then the admin runs, in a project folder of this store (or with --mapping <path> or --store <the admin's local store name>):
         secrets recipient add "<id>" <age-public-key> --groups <groups>
   4. Then, on this machine (I can run this step):
      - first: secrets doctor --store <local store name> (omit --store when no local store exists)
      - keep the lines about local changes, unpushed commits, and links;
      - when `secrets store list` has no row with the URL <store URL>: secrets store clone <store URL>
      - else: secrets store sync <local store name>

   Do not send me the key file or the private key.
   ```

   - Give the groups that the task needs: `dev` for development values, `prod` and `deploy` only when the operator decides.
   - The key file is the key file that the CLI selects ([[dev-knw-nsec-model]] § Identities and the key selection). The `doctor` Key section shows the selection (`key selection: …`) and the path. `secrets keygen --public` prints the public key of that key file: with an identity, the key of the identity.
   - When the selected key file is the key file of an identity, and it is missing or cannot be used (`doctor`: ``→ run `secrets identity list` to check the key file of the identity <name>``), do not use step 1a. Run `secrets identity list`, and read the identity row (the name, the key file path, and its state). When the remedy is clear and the task needs it, repair the identity with the commands of [[dev-knw-nsec-setup]] § Identities, and report the change. Else report the `doctor` line and the identity row to the operator ([[dev-knw-nsec-rules]] § Rule 12).
   - When the key is in another file, the operator can set `SOPS_AGE_KEY_FILE` to that file in place of step 1a.
   - On a new machine, the operator can also run `secrets setup` in their own terminal and pick "join a store of your team". It makes the key, shows the id, the public key, the fingerprint, and the exact admin command, and clones the store when the admin has added the machine ([[dev-knw-nsec-setup]] § A new machine for a store).
   - After the admin adds the key, run step 4 yourself. Its plain doctor must run before clone or sync. Then run `secrets doctor --online` with the same mapping and store options.
5. **Use a vault text, or write the request for a vault text.** Use this step when a task needs a password, a login, recovery codes, a private key, or another text from the vault. A vault text never reaches your context ([[dev-knw-nsec-rules]] § Rule 14).
   - Run `secrets vault list` to find the entry name and its group (names only; it decrypts nothing).
   - **A program that reads the text from stdin.** Pipe the text into that program, in one command. `secrets vault show` prints the text only to a terminal, so give it a pseudo-terminal:
     ```sh
     script -qec 'secrets vault show <entry name>' /dev/null | <program that reads the text from stdin and prints nothing>     # Linux (util-linux)
     script -q /dev/null secrets vault show <entry name> | <program that reads the text from stdin and prints nothing>        # macOS
     ```
     The program must not print what it reads. When you are not sure, add `2>/dev/null` to the program, and read its exit status. The program gets the screen form, not always the exact text: the CLI replaces control characters (`\xNN`), and the pseudo-terminal can change the line ends. When the program needs the exact text, ask the operator (the request below).
   - **A new text that you can make**, for example a new password: pipe a generator into `secrets vault set <entry name> --group <group>` ([[dev-knw-nsec-rules]] § Rule 1).
   - **A step that shows the text on a screen**, for example a login form in a browser or a console sign-in: a person does that step. Write the request below.
   - Use `secrets vault show --copy` only when the operator asks for the text on their clipboard. Never read the clipboard.

   ```text
   The task needs a text from the vault: <what, for example the password of the AWS root account>.
   Vault entry: <entry name> (group <group>)   (or: I do not know the entry name)
   I do not read vault texts. Please do this step yourself: <the exact step, for example "sign in to the AWS console and create the access key">.
   You can see the text in your own terminal with: secrets vault show <entry name> (or --copy: the CLI clears the clipboard after 30 s)
   Tell me when the step is done. Do not send me the text, and do not put it in a file, a command, or a message for me.
   ```

   - When the task needs the text in the process environment of a program, it is a value of an environment, not a vault use. Tell the operator. The operator decides. Never put a value of an environment into the vault, or a vault text into `secrets.toml`.
   - A machine that is not in the group of the entry shows `no access` in `secrets vault list`. Report it. Do not ask for group access unless the operator says so.
   - When the operator pastes the text anyway, follow step 7.
6. **Send the request.**
   - In an interactive session, write it in your reply and wait for the operator.
   - In a headless session, follow [[dev-hinit-nsec]]: put the request in your result as a blocker. Do not guess and do not wait in a loop.
7. **Never accept a value.** Never ask the operator to paste a value or a vault text into the chat, a file, a message, or a command. If the operator pastes one anyway:
   - do not repeat it and do not use it;
   - tell the operator that the value is now in the session transcript;
   - follow [[dev-knw-nsec-rules]] § If a value leaks (the value changes at its provider).
8. **Check the result.** After each write (your pipe, or the operator with `secrets set` or in `secrets ui`), run plain `secrets doctor` with the task's mapping, store, and environment options. Keep the lines about local changes, unpushed commits, and links. Then run `secrets doctor --online` with the same options, or run `secrets pull --check` again. The cached clone can be older than a remote change. A successful write on this machine already updates its clone. The `fail` lines for these names must be gone.
9. **Continue the task.** Run `secrets pull`, then the normal command of the program ([[dev-sk-nsec-run_app]]). Do not read the values from the UI, from `secrets export`, or from `.env.local` to check them.

# Output

- Each value that you can make or pipe: written with `secrets set` from a pipe, and reported (the secret name, the environment, and the revision)
- One request to the operator only for each value that only the operator has and each key change of an admin, with the reason and the exact commands
- No value in the request, in your context, in a command that you type, or in a file
- After each write: a `secrets doctor` result or a `secrets pull` without the missing values
- For a vault text: a pipe into the program with masking, or one request for the step of the operator, with the entry name only
- Never a `secrets ui` run, a page read, an open of its login link, a vault text in your context, or a clipboard read by you
