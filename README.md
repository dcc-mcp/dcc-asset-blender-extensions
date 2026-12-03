# DCC-MCP Blender Extensions

<p align="center">
  <img src="docs/assets/dcc-asset-blender-extensions.svg" alt="DCC-MCP · BLENDER-EXTENSIONS" width="600">
</p>

## Agent workflow

AI agents should use installed package skills through the shared gateway. IDE
users may continue to use the MCP endpoint.

### Install or update the CLI

`dccmcp` is the preferred control path for every shell-capable agent. If
it is missing, ask the user before installing the latest official release:

On Linux/macOS, download and inspect the installer:

```bash
curl -fL https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.sh -o install-cli.sh
cat install-cli.sh
```

After completing the inspection and obtaining the user's permission to install:

```bash
sh ./install-cli.sh
```

On Windows PowerShell, download and inspect the installer:

```powershell
Invoke-WebRequest https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.ps1 -OutFile .\install-cli.ps1
Get-Content -Raw .\install-cli.ps1
```

After completing the inspection and obtaining the user's permission to install,
run the reviewed local installer under the current execution policy:

```powershell
& .\install-cli.ps1
```

Keep an official build current through the release manifest:

```bash
dccmcp update check
```

Only after the user explicitly confirms the update:

```bash
dccmcp update
```

Run the update using the executable you intend to update. `dcc-mcp-cli` remains
a compatibility entry point where installed; when updating that executable, use
`dcc-mcp-cli update`. The older `update apply --yes` form is also accepted.

`update` downloads and stages the latest CLI. In CLI v0.23.3, a later
ordinary command such as `dccmcp list` can apply the staged update during
startup. Help, version, `update inspect`, `update discover`, and `doctor` do
not apply it; `--no-update-maintenance` also skips automatic application. The
update does not replace a running `dcc-mcp-server`; update that server in its
own environment.

Use `--require-gateway` for task calls so Gateway audit/stats records them.
This fails closed instead of falling back to direct MCP. Choose one stable
`<task-id>` and pass it to every tool call with `--agent-session-id`. This sets
`_meta.agent_context.session_id`; reuse the same ID in `stats --session-id`
after the task.

```bash
dccmcp dcc-types
dccmcp list
dccmcp search --query "<task>" --dcc-type <host>
dccmcp describe <tool-slug>
dccmcp call <tool-slug> --require-gateway --agent-session-id "<task-id>" --json '{"key":"value"}'
```

If the package skill is not active, call
`dccmcp load-skill <skill-name> --dcc-type <host>`. After the task,
query `dccmcp stats --range "<task-window>" --session-id "<task-id>"` and pass only
bounded evidence to the `review_skill_improvement` prompt from
`dcc-mcp-skills-creator`.
Choose a supported `--range` covering the full task start-to-review window;
see `dccmcp stats --help`.


![Workflow showcase](docs/images/dcc-asset-blender-extensions-showcase.webp)

Search and download checksum-verified add-on packages from the official
[Blender Extensions](https://extensions.blender.org/) repository.

This provider does not modify Blender. Its `blender_extension_package` output
can be passed to the companion [`blender-extensions` host skill](https://github.com/dcc-mcp/dcc-mcp-blender/tree/main/src/dcc_mcp_blender/skills/blender-extensions)
provided by the Blender adapter when available and loaded. Plan an installation
before requesting it; the host skill declares Blender 4.5 or newer.

## Install

```bash
dccmcp marketplace install dcc-asset-blender-extensions
```

The official marketplace already lists this provider. `marketplace add` adds a
catalog source, not an individual provider repository.

## Download boundaries

Choose an empty output directory. After SHA-256 verification, a download
replaces an existing file with the same archive name without an overwrite
prompt. The downloader also writes and cleans up a fixed `<archive>.part` file,
which can overwrite an existing file at that path. It validates the initial
archive URL as HTTPS on `extensions.blender.org`; redirects are not separately
restricted by the downloader. It does not enforce a download size limit.

## Tools

- `search_blender_extensions`
- `inspect_blender_extension`
- `download_blender_extension`
