# scoop-bucket

Scoop bucket for [DainNode](https://github.com/Velmet44/DAIN) — the DAIN
compute-node agent (donate your PC's idle power to a private AI inference
cluster).

```powershell
scoop bucket add dain https://github.com/Velmet44/scoop-bucket
scoop install dainnode
```

Or one line (installs Scoop if needed, then the node):

```powershell
irm https://raw.githubusercontent.com/Velmet44/DAIN/main/Scripts/install-node.ps1 | iex
```

The manifest tracks DAIN's floating `latest` release with a date-based
version derived from the release timestamp, so `scoop update dainnode`
always lands on the newest build. The DAIN release workflow re-syncs this
manifest automatically on every publish — no manual hash updates, ever.
