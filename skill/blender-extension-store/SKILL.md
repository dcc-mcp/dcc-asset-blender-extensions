---
name: blender-extension-store
description: Search, inspect, and download add-ons from the official Blender Extensions repository.
license: MIT
compatibility: "dcc-mcp-core 0.19+, Python 3.9+"
metadata:
  dcc-mcp:
    version: v0.1.1
    dcc: blender
    layer: domain
    lifecycle: experimental
    tags:
      - asset
      - blender
      - extension
      - addon
      - download
    search-hint: "Blender Extensions official addon repository search download"
    produces: [blender_extension_package]
    tools: tools.yaml
---

# Blender Extension Store

Use this skill for the official `extensions.blender.org` repository. It returns
a checksum-verified package but does not modify Blender. Pass the `package` to
the companion `blender-extensions` host skill supplied by the Blender adapter,
when available and loaded. Plan before installing; the host skill declares
Blender 4.5 or newer.

Use an empty output directory: a successful verified download replaces an
existing archive of the same name without prompting, and the fixed `.part` file
may overwrite and remove a pre-existing file. The initial archive URL must be
HTTPS on `extensions.blender.org`; redirects are not separately restricted.
The downloader does not enforce a size limit.
