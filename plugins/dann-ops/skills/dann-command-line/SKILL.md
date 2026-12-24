---
name: dann-command-line
description: 'Administer DANN with its command line `dann`, from 2027.1.0: install it, sign in through the browser, run it unattended as an Instance Application, find the command for a task, read JSON output and exit codes, and act when the console refuses. Use for "dann login", "dann CLI", "script the console", "DANN in a pipeline", "DANN_*", "dann exits 3".'
---

# The command line `dann`

Applies to DANN `2027.1.x`. `dann` does what the console's pages do, through the same admin API, and needs a console
from `2027.1.0`. Confirm the console's version, and stop if it is outside `2027.1.x`; for a `2027.0.x` service use this
plugin's release `2027.0.0`:

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://console:8080/actuator/info   # build.version
dann --version
```

## Licence

`dann` needs no licence of its own. What the installation's licence does not cover, the console refuses (exit `3`), as
on its pages. `dann licence show` shows the active licence; tiers: `dann-licensing` skill.

## Install

| System | Command | Installed to |
| :--- | :--- | :--- |
| Linux, macOS | `curl -fsSL https://dann.se/cli/install.sh \| sh` | `~/.local/bin` |
| Windows (PowerShell) | `irm https://dann.se/cli/install.ps1 \| iex` | `%LOCALAPPDATA%\Programs\dann` |

`DANN_INSTALL_VERSION=2027.1.0` pins a version (do so in a pipeline) and `DANN_INSTALL_DIR` names another folder. With
`curl … | sh`, set them on `sh`: `curl -fsSL https://dann.se/cli/install.sh | DANN_INSTALL_VERSION=2027.1.0 sh`.

`dann update` changes to the newest version, `dann update --to 2027.1.0` to one you name. `dann uninstall` deletes the
program and the consoles and sign-ins it keeps; it asks first, or takes `--yes`. Run it only when the operator asks.

## Sign in

```bash
dann login https://console.example.com                 # opens the browser; the operator signs in and allows it
dann login https://console.test.example.com --name test
dann console list                                      # `dann console use <name>`, or --console <name> on one command
dann whoami
```

- **The operator signs in and allows it, never you.** Ask them to run `dann login` themselves, in a browser on the same
  computer. The commands then act as that admin, with what that admin may do.
- The sign-in is not renewed: when it ends, commands exit `4`, and the operator signs in again.
- The address is the console's origin, over `https`; `http` only for a console on this computer.
- A certificate from a private authority: `--ca-certificates <pem>`, kept with that console.

## Run unattended

A program acts as an **Instance Application**. It holds instance permissions only: it may create a realm or run
migrations, never act inside a realm. Creating one with a secret needs `DANN_INSTANCE_ISSUER` on the console.

```bash
dann instance-application create --label "Upgrade pipeline"          # shows the client id
dann instance-application-permission grant --client-id "$ID" --operation run-migration
dann instance-application-secret issue --client-id "$ID" --label "Upgrade pipeline" --secret-file dann-client-secret
```

`permission grant` replaces everything it held: name every operation it is to keep. `dann operation list` names them.

| Variable | Holds |
| :--- | :--- |
| `DANN_CONSOLE_URL` | The console's address, where `--console` names none |
| `DANN_CLIENT_ID`, or `…_CLIENT_ID_FILE` | The client id, or a file holding it |
| `DANN_CLIENT_SECRET`, or `…_CLIENT_SECRET_FILE` | The secret, or a file holding it; prefer the file |
| `DANN_TLS_CA_CERTIFICATES` | A PEM file of certificates to trust beside the operating system's |
| `DANN_CONFIG_DIR` | The folder `dann` keeps its consoles and sign-ins in |
| `DANN_INSTALL_URL` | Where `dann update` and the installers download from, in place of `https://dann.se/cli` |

With a client id set, `dann` acts as the Instance Application even where an admin is signed in.

## Find a command

A command is a thing and an act: `dann realm create`, `dann user invite`, `dann delivery list`.

1. `dann --help` lists the things, `dann <thing> --help` its acts, `dann <thing> <act> --help` the options. Read the
   last before running a command you have not used; never guess an option.
2. The same is at <https://dann.se/docs/command-line/reference>.
3. For an operation with no command: `dann api GET /api/license`, with `--body-file` for a body.

## Traps

1. **A secret is shown once.** Give `--secret-file <new file>`, so it reaches neither your transcript nor a log. The
   command fails if the file exists.
2. **A secret is never an argument.** It is typed, or read from a file (`--setup-key-file`, `--password-file`).
3. **`--yes` answers the question that states what an act costs.** Run without it first, show the operator what it says,
   and add `--yes` only after they agree. With nobody at the terminal and no `--yes`, the command exits `2` and changes
   nothing.
4. **`--json` writes the console's own JSON** to standard output; messages and refusals go to standard error.
5. **Long lists are paged**: where a command takes them, `--limit` says how many and `--after` goes on.

## Exit codes, and what to do

| Code | Means | Do |
| :--- | :--- | :--- |
| `0` | Done | |
| `1` | Declined, or something on this computer stopped it | Read the message: a file that exists or cannot be read, no folder |
| `2` | The command is wrong as written, or a question had nobody to answer it | Read `--help`; for a question, trap 3 |
| `3` | The console refused, or could not carry it out | Read the message, below |
| `4` | Not signed in, the sign-in ended, or the Instance Application is not accepted | `dann login`, or check the client id and secret |
| `5` | The console could not be reached | Address, network, certificate (`--ca-certificates`) |

When the console refuses (`3`), the message opens with the HTTP status:

- `403` naming the licence: say which tier it needs (`dann-licensing` skill).
- `403` otherwise: the admin or Instance Application lacks the permission. `dann whoami` says who is acting. Name the
  operation to the operator and let them grant it, or ask with `dann permission-request create`. Never look for a way
  around it.
- `400`, `409`: the message says which value. Correct it; do not repeat the command unchanged.
- `5xx`: the console's log, and the `dann-troubleshooting` skill.
- Every refusal names a trace ID: look it up in the console's logs and traces. `TRACEPARENT` in the environment (W3C
  Trace Context) puts the commands of a pipeline in the pipeline's own trace.
- `dann login` refused with `access_denied`: the admin cancelled, or sign-in to the command line is turned off
  (`command-line-sign-in`, `dann instance-setting list`). Turning it on is the operator's decision.

## Default action

`dann whoami`. Exit `4`: have the operator run `dann login`. Then find the command, read its `--help`, show the operator
the command that changes something before you run it, and read the result back with the matching `show` or `list`.
