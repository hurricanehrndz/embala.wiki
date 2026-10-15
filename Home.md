# embala

> *embalar* (es/pt): to pack.

embala turns binaries you already built into native installers. You bring
prebuilt executables — from any language or build system — and one
`embala.toml`; embala writes `.msi`, `setup.exe`, `.app`, `.pkg`, and `.nupkg`
**natively, from any host OS**: no WiX, no Wine, no macOS host, no `choco.exe`
at build time. Every format is verified against its real target, and builds are
byte-reproducible when unsigned (see
[[Verification-and-Reproducibility]]).

New here? Start with [[Getting-Started]].

## Which format do I need?

| You want | Use | Page |
|---|---|---|
| Windows per-machine install, fleet deployment (GPO/Intune/SCCM), silent `msiexec`, optionally a Windows service or a system `PATH` entry | MSI | [[MSI]] |
| Windows wizard installer: per-user (no UAC) or per-machine, license page, components, shortcuts | setup.exe | [[Setup-Exe]] |
| Windows install-time logic beyond the declarative config (scripting, registry, PATH) | setup.exe + Lua | [[Lua-Scripting]] |
| macOS drag-and-drop app | `.app` bundle | [[App-Bundle]] |
| macOS managed / scripted install of a file tree, with optional `preinstall`/`postinstall` scripts and per-file modes | `.pkg` | [[Pkg]] |
| A CLI on the Windows `PATH` via Chocolatey | `.nupkg` | [[Nupkg]] |

## All pages

- [[Getting-Started]] — from prebuilt binary + one TOML to a `dist/` full of
  installers.
- [[Configuration-Reference]] — every `embala.toml` field, type, default, and
  validation rule.
- [[MSI]] — the deliberately small Windows Installer package: per-machine,
  clean upgrades, fleet-friendly, optional service and `PATH` entry.
- [[Setup-Exe]] — the graphical wizard installer: install modes, CLI flags,
  log-driven uninstall.
- [[Lua-Scripting]] — the `embala.*` API the installer runs on: declarative
  lowering, raw scripts, what rolls back and what doesn't.
- [[Porting-from-NSIS]] — mapping an existing NSIS installer onto embala, worked
  through a representative `installer.nsis`: construct table plus WebView2,
  previous-install, and delete-data idioms.
- [[App-Bundle]] — the macOS `.app` layout, Info.plist mapping, and icon
  pipeline.
- [[Pkg]] — the macOS flat package: payload facts, file and directory modes,
  install scripts, sudo-free home-domain installs, and the honest
  no-uninstaller story.
- [[Nupkg]] — Chocolatey packages for executables on PATH: embedded vs
  download styles, nuspec metadata.
- [[Code-Signing]] — the `[sign]` mechanism, tool compatibility, and what
  signing actually changes for your users.
- [[Verification-and-Reproducibility]] — how each format was verified on real
  targets, and why identical inputs give identical bytes.
