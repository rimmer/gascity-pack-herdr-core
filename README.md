# Herdr Core runtime pack

A Gas City RPP v0 session provider backed by [Herdr Core](https://herdr.dev)'s `hc` terminal runtime. It exposes the runtime name `herdr-core` and stores session metadata under the city-local `.gc/herdr-core/` directory.

## Requirements

- Gas City 1.5.1 or later with PackV2 support.
- Herdr Core `hc` on `PATH`, with its core running and reachable in the invoking process's `HC_SESSION`.
- Python 3.9 or later for the bundled adapter.
- A writable city-local `.gc/` directory.

## Install in a city

Clone this repository into `runtimes/herdr-core` inside the city. Add the import to the city's root `pack.toml`:

```toml
[imports.herdr-runtime]
source = "./runtimes/herdr-core"
```

Select the runtime in the city's `city.toml`:

```toml
[session]
provider = "herdr-core"
```

Gas City resolves `./assets/gc-session` relative to the imported pack, not the city. A city-local checkout lets the adapter find the city root from its own path. For a checkout or cached import outside the city, set `GC_CITY` to the consuming city's absolute path in the environment of the process that runs the adapter. Prefer city-local checkouts when one supervisor runs multiple cities.

## Run a named session over SSH

By default all sessions are local. For a remote session, install this same
pack on both machines. Give the session a stable runtime handle (for example
`builder`), and add `.gc/herdr-ssh.json` in the **controller city**:

```json
{
  "builder": {
    "host": "build-machine",
    "ssh_config": "/home/operator/.ssh/config",
    "template": "builder"
  }
}
```

`host` is an OpenSSH destination or alias. Configure a dedicated identity,
a pinned host key and a suitable connection timeout. `ssh_config` is optional;
without it OpenSSH reads its normal configuration. `template` is optional:
when set, the handle and `GC_TEMPLATE` must match each other on start.
Reserve each configured handle for SSH; stop any existing session before
changing its route. Other sessions continue using the local Core.

On the **remote machine**, bind the public key to a forced command in
`authorized_keys`. Prefix the dedicated public key with
`restrict,pty,command="/home/operator/bin/build-session"` and a space.

Example executable `build-session` for a Unix host with Python 3.9+:

```sh
#!/bin/sh
set -eu
export PATH="$HOME/.local/bin:$PATH"
export GC_CITY="$HOME/build-city"
export HC_SESSION=build
export HC_SOCKET="$GC_CITY/.gc/core.sock"
cd "$HOME/workspace"
exec "$HOME/herdr-pack/assets/gc-session" serve builder 'exec /bin/sh'
```

Create the workspace and city directory first. The city needs a `city.toml`
and writable `.gc/`, not a second supervisor. Set `HC_SOCKET` to a short
absolute Unix socket path to start Core on demand, or omit it and run Core
yourself. Replace `exec /bin/sh` with the desired program. Treat the key as
access to that program and anything it can execute, **not** as a sandbox.

The remote side chooses the command, working directory and environment.
Only initial input and readiness settings cross the SSH boundary on start,
not local paths, overlays, setup scripts or environment variables. Metadata
stays local. Only attach allocates a PTY. The controller checks remote handles
after a start request and until a successful stop, including across restarts.
An unreachable host never causes a local launch.

### Optional session context

For deployments needing per-session context, add `context_command` (a JSON
array of executable and arguments) to a route. The pack appends `start` or
`is-running`; the command must output one JSON value. The value travels on
SSH stdin, not in command arguments. Protect the route file as executable
configuration. On the remote host, set `GC_HERDR_SSH_HOOK` to an executable
path before `serve`. It receives an operation as its only argument and the
context on stdin (JSON `null` if absent). `start` runs before launch,
`is-running` on a live probe, and `stop` on stop or a dead probe. These
operations are serialized per handle. Make cleanup idempotent. Hooks must
not log sensitive context; a disconnected machine cannot run cleanup.

## Check the runtime

With the intended Core selected and available to `hc`, run from the city:

```sh
gc config show --json
gc runtime check herdr-core
gc runtime conformance herdr-core
```

`gc runtime conformance` starts a disposable terminal named for its generated test session and stops it afterward. Do not run these checks against a Core whose existing sessions must not be disturbed: runtime checks send and stop test sessions.

To run the checks on a separate Core, use a short, unused `HC_SESSION` name. In the same shell, select it before starting Core and keep it set through cleanup:

```sh
export HC_SESSION=hctest
hc server start
# Run the checks above.
hc server stop
```

See the Gas City [pack authoring guide](https://github.com/gastownhall/gascity/blob/v1.5.1/docs/guides/shareable-packs.md) and [runtime provider reference](https://github.com/gastownhall/gascity/blob/v1.5.1/docs/reference/exec-session-provider.md).
