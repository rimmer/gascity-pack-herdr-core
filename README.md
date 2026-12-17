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
