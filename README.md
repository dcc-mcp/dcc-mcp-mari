# DCC Buddy for Mari

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dcc-mcp/artwork/93d5f7b55ddb6877c1e3857d3e64252e6b17d667/studio/adapters/mari/lockup-dark.svg">
    <img src="https://raw.githubusercontent.com/dcc-mcp/artwork/93d5f7b55ddb6877c1e3857d3e64252e6b17d667/studio/adapters/mari/lockup-light.svg" alt="DCC Buddy for Mari" width="600">
  </picture>
</p>

Production-oriented [DCC Buddy](https://github.com/dcc-mcp) adapter for Foundry
Mari. It exposes project, geometry, channel, node graph, layer, shader, image,
and texture-export workflows as typed tools without arbitrary Python execution.
The host plugin supports Mari 5.0 and newer while keeping the DCC Buddy runtime
in a separately installed Python 3.9+ sidecar.

<!-- dcc-mcp-coverage-pointer:start -->
<!-- Generated from dcc-mcp-catalog.yml by scripts/generate_adapter_pointer.py in dcc-mcp/dcc-mcp-core. Do not edit by hand. -->
## Part of the DCC Buddy host matrix

**dcc-mcp-mari** — Mari adapter for typed project, geometry, channel, node-graph, layer,
shader, image, and export workflows.

It is one of **49 host adapters** in the DCC Buddy catalog. Every adapter speaks the
same MCP protocol and builds on the same core runtime contract; each one exposes the
tools its own host needs on top of that.

- [All host adapters and install metadata](https://dcc-mcp.github.io/ecosystem)
- [Host matrix on the core README](https://github.com/dcc-mcp/dcc-mcp-core#readme)
- [Showcase](https://dcc-mcp.github.io/showcase)

This block is generated from the catalog entry in
[`dcc-mcp-catalog.yml`](https://github.com/dcc-mcp/dcc-mcp-core/blob/main/dcc-mcp-catalog.yml).
Re-run the generator after changing the catalog.
<!-- dcc-mcp-coverage-pointer:end -->

## Architecture

Mari loads a small standard-library plugin on its GUI thread. The plugin owns an
authenticated loopback socket and starts the separately installed DCC Buddy
sidecar. A Qt timer executes bounded Mari API commands on the host thread, while
networking, discovery, jobs, and Gateway integration stay outside Mari's bundled
Python environment.

## Install

Install the standard DCC-MCP CLI first. It is the supported way to discover
hosts, install adapters, and register skills for agent sessions.

```powershell
irm https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-cli/main/scripts/install-cli.ps1 | iex
```

The installer updates the user `PATH` but not the current terminal session. Close
this terminal and open a new one before running the commands below, otherwise
`dccmcp` may not be found.

```powershell
dccmcp --version
dccmcp install --dcc-type mari --yes
dccmcp doctor --dcc-type mari
```

The `dcc-mcp-cli` command remains available as a compatibility alias for
existing scripts. See the [CLI repository](https://github.com/dcc-mcp/dcc-mcp-cli)
for platform-specific installers and release assets.

The authoritative agent-first lifecycle, platform paths, stable JSON schema,
exit codes, recovery behavior, and troubleshooting are in
[`install.md`](install.md).

Custom Mari executables or script directories are the host-side exception: use
the adapter-owned commands below after preparing the external interpreter with
the adapter wheel and `dcc-mcp-core>=0.22.2`:

```powershell
dcc-mcp-mari install --dcc-path <mari-executable> --python <python> --dry-run --json
dcc-mcp-mari install --dcc-path <mari-executable> --python <python> --yes --json
```

Restart Mari after installation. The default Windows target is
`Documents/Mari/Scripts`. Override it for a custom `MARI_SCRIPT_PATH`:

```powershell
dcc-mcp-mari install --dcc-path <mari-executable> --python <python> --script-dir "D:/Mari/Scripts" --yes --json
```

Use `dcc-mcp-mari verify --dcc-path <mari-executable> --python <python> --json`
to check readiness. The readiness probe selects by DCC type, not by the
receipted Mari instance, so with multiple instances it may probe a different
one. Inspect `detected.sidecar.entry` and confirm the intended instance before
relying on the result.

Uninstall only this adapter's startup files:

```powershell
dcc-mcp-mari uninstall --dcc-path <mari-executable> --python <python> --yes --json
```

## Capability groups

- `mari-session`: connection and full project lifecycle, including archive,
  rename, duplicate, and removal.
- `mari-geometry`: geometry and channel lifecycle.
- `mari-nodegraph`: nodes, connections, and layer stacks.
- `mari-lookdev`: shaders, images, export items, and texture export.

All host mutations require a live Mari process. File inputs must be existing
absolute paths, output parents must already exist, and destructive operations
are explicitly annotated for DCC Buddy clients.

Texture export runs in the background. Its completion check waits for planned
files to be non-empty and stable, but does not distinguish newly exported files
from existing files at the same paths. Use a fresh, existing output directory
and check the result before retrying or relying on exported files.

## Development

```powershell
python -m pip install -e ".[dev]"
python -m ruff check src tests
python -m ruff format --check src tests
python -m pytest
python -m build
python -m twine check dist/*
```

Mari Python API reference: [Using Python in Mari](https://learn.foundry.com/mari/content/software_api_overview/using_python/python_in_mari.html).
