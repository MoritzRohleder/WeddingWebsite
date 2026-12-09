# Configuration

This file describes how the operator configures and administers the application. The settings of the hosts are
described in the [data model](data-model.md).

> [!NOTE]
> This file is not complete yet. The configuration of the operator settings → WW-SET-001 is added later.

## Host Account Commands

The host accounts are created and removed by the operator → WW-HOST-001. The application provides commands for this,
so that no passwords are stored in the configuration.

A command is passed as arguments when the application is started, e.g. as a short-lived second container next to the
running website:

```bash
docker compose run --rm app host create --username anna
```

Without Docker, the same command is run with `java -jar weddingwebsite.jar host create --username anna`. The command
works independently of where the application runs.

| Command | Purpose |
|---------|---------|
| `host create --username <name>` | Creates a host account |
| `host set-password --username <name>` | Sets a new password, e.g. if a host forgot it |
| `host list` | Lists all host accounts with the time until which they are locked → WW-HOST-002 |
| `host delete --username <name>` | Deletes a host account after a confirmation |

**Passwords:** A password is never passed as an argument, as it would be stored in the shell history and be visible in
the list of processes. The command asks for it without showing the input. Scripts can pass it with `--password-stdin`.

**Command mode:** If a command is passed, the application does not start the web server and no background jobs, runs
the command and exits. This way, the command can run while the website is running, without occupying its port or
sending notifications twice.

**Effect:** The command writes to the same database as the running website, so a created account can log in
immediately. Sessions are held in the memory of the running website → [Data Model](data-model.md), so the command
cannot end them. A new password applies from the next login.
