# MSI

embala builds a Windows Installer database (`.msi`) directly — no WiX, no Wine,
no .NET on the build host. It writes the CFB container, the relational tables,
and the embedded MSZIP cabinet itself, so the `msi` format cross-builds from
Linux or macOS the same as from Windows.

The honest part up front: **this is a deliberately small MSI.** It installs
your files under Program Files for all users, drops one Start-menu shortcut,
registers in Add/Remove Programs, and uninstalls cleanly. It does not paint a
wizard, let the user pick a directory, or manipulate `PATH`. If you need any of
that, the `msi` format is the wrong tool — build a [[Setup-Exe]] instead. The
[Limitations](#limitations) section lists every corner the format deliberately
cuts.

## What you get

A single per-machine, 64-bit `.msi`. Installing it (double-click or `msiexec`)
produces:

| Result | Detail |
|---|---|
| Files under Program Files | Installed into `Program Files\<display-name>\` (the 64-bit `ProgramFiles64Folder`), preserving your nested `dest` paths. |
| One Start-menu shortcut | Placed directly in the Start-menu programs list (no app subfolder), labelled `display-name`, targeting `main-executable`. |
| Add/Remove Programs entry | Shows up in **Settings → Apps** / **Programs and Features** with your name, publisher, version, and description. |
| Clean uninstall | Via Settings, Programs and Features, or `msiexec /x`. Removes the files, the shortcut, and the ARP entry — no leftovers. |

The install is per-machine (`ALLUSERS=1`), so it writes to Program Files and
requires elevation, exactly like any other system-wide MSI.

This is the entire install-time UI — msiexec's basic progress dialog, captured
on Windows 11 (there is no wizard; that's [[Setup-Exe]]'s job):

![msiexec basic progress dialog](images/msi-progress.png)

## Config

Add an `[msi]` section to `embala.toml`. Three fields, all required:

| Field | Type | Meaning |
|---|---|---|
| `arch` | `"x86_64"` or `"aarch64"` | Target architecture. No other value parses (32-bit configs are rejected at parse time). |
| `files` | array of `{ src, dest }` | Payload. `src` is resolved relative to the config file; `dest` is the `/`-separated install path under the install directory. |
| `main-executable` | string | The `dest` the Start-menu shortcut points at. Must equal one of the `files` dests. |

The identity that ends up *inside* the MSI comes from your `[package]` table,
not from `[msi]`. Here is where each `[package]` field surfaces:

| `[package]` field | Surfaces as | Where the user sees it |
|---|---|---|
| `display-name` | ProductName | ARP display name, install-folder name, shortcut label |
| `version` | ProductVersion | ARP version; drives upgrade detection |
| `publisher` | Manufacturer | ARP "Publisher" |
| `description` | ARP Comments | ARP details / "Comments" |
| `homepage` | ARP "More information" link | ARP details (omitted if unset) |
| `name` | registry key + artifact file name | not user-facing; part of the output name `<name>-<version>-<arch>.msi` |
| `identifier` | UpgradeCode / ProductCode seed | not user-facing; see [Upgrades](#upgrades) |

`homepage` is the only optional one — leave it out and the "More information"
link simply isn't authored.

### Example

```toml
[package]
name = "hello"
display-name = "Embala Hello"
version = "0.1.0"
identifier = "ca.hrndz.embala.hello"
publisher = "Carlos Hernandez"
description = "A tiny demo app"
homepage = "https://github.com/hurricanehrndz/embala"

[msi]
arch = "x86_64"
main-executable = "hello.exe"
files = [
  { src = "dist/hello.exe", dest = "hello.exe" },
  { src = "dist/readme.txt", dest = "data/readme.txt" },
]
```

This installs `hello.exe` and `data\readme.txt` under
`Program Files\Embala Hello\`, with a Start-menu shortcut named "Embala Hello"
that launches `hello.exe`.

A few validation rules worth knowing (all enforced at parse or build time):

- `version` must be numeric `x.y.z` — MSI requires it. `0.1.0-beta` is
  rejected (`package.version must be numeric x.y.z`).
- `identifier` must be reverse-DNS-like (`com.example.app`).
- `name` must match `[a-z0-9-]+`.
- Every string that lands in the database must be ASCII. A non-ASCII
  `publisher`, `display-name`, etc. fails the build with
  `msi <field> must be ASCII (MSI databases are Windows-1252)`.
- Each `dest` must be a relative `/`-separated path with no empty or `..`
  segments, and no two files may share a `dest`.

## Upgrades

embala derives the MSI GUIDs deterministically from your `identifier`, so
upgrades work without you tracking any codes by hand:

- The **UpgradeCode** (the product-line identity) is derived from `identifier`
  alone. It is stable across every version you ship.
- The **ProductCode** (this specific release) is derived from `identifier` +
  `version`, so it changes each release.

The single rule you must follow: **keep `identifier` stable across releases.**
As long as it doesn't change, every build shares one UpgradeCode, and Windows
treats each new version as an upgrade of the same product.

Installing v2 over v1 is an in-place **major upgrade**: the installer detects
the older version, removes it before laying down the new files
(`RemoveExistingProducts` runs early, right after install validation), and
leaves **exactly one** Add/Remove Programs entry — never two side-by-side.

**Downgrades are blocked.** If a newer version is already installed, running an
older installer refuses with:

> A newer version of [ProductName] is already installed.

(`[ProductName]` expands to your `display-name`.) This is a launch condition,
so it fails cleanly up front rather than half-installing.

Because GUIDs are deterministic, builds are also byte-reproducible: the same
spec produces the same `.msi` every time.

## Limitations

These are scope decisions, not bugs. The `msi` format is intentionally the
"install my files and give me a clean uninstall" option. It deliberately does
**not** do the following:

| Limitation | Detail |
|---|---|
| Per-machine only | Always installs for all users into Program Files (`ALLUSERS=1`). No per-user install mode. |
| Fixed install directory | Always `Program Files\<display-name>\`. The user cannot choose a different location. |
| No UI / dialogs | No wizard, no license page, no feature tree, no directory picker. You get msiexec's basic progress bar and nothing else — there is no Dialog/Control authoring at all. |
| Single feature | Everything installs as one feature, all-or-nothing. No optional components to select. |
| Start-menu shortcut only | One shortcut, in the Start menu. No desktop shortcut, no quick-launch, no multiple shortcuts. |
| No PATH or registry authoring | Does not add the install dir to `PATH` and writes no application registry keys on your behalf. (One internal HKCU marker exists purely as the shortcut's key-path; it is not for your use.) |
| ASCII strings only | The database is Windows-1252; any non-ASCII metadata fails the build rather than silently mangling. |
| ~2 GiB per-file ceiling | Each file's size is a 32-bit field, so a single payload file above ~2 GiB is rejected (`msi payload too large`). |
| 64-bit x86_64 / aarch64 only | No 32-bit target. aarch64 is supported and shipped; x86_64 is verified end-to-end on real Windows, while aarch64 artifacts are cross-compile-tested but not yet verified on ARM64 hardware. |

If you want **per-user installs, a wizard UI, selectable components, multiple or
desktop shortcuts, a license prompt, or `PATH` manipulation**, use the
[[Setup-Exe]] format instead — that is exactly what it exists for. See
[[Getting-Started]] for choosing a format and [[Configuration-Reference]] for
the full config schema.

## Silent install / uninstall

The MSI runs fully unattended with standard `msiexec` flags — nothing
embala-specific:

```shell
:: Silent install (no UI, all users — run elevated)
msiexec /i hello-0.1.0-x86_64.msi /qn

:: Silent uninstall by package file
msiexec /x hello-0.1.0-x86_64.msi /qn

:: Or uninstall by ProductCode (from Add/Remove Programs)
msiexec /x {PRODUCT-CODE-GUID} /qn

:: Log a troublesome install
msiexec /i hello-0.1.0-x86_64.msi /qn /l*v install.log
```

Because it's a plain per-machine MSI, it also deploys through Group Policy, SCCM,
Intune, and similar fleet tooling with no special handling.

## Signing

embala can sign the finished `.msi` for you — it never implements a signature
format, it shells out to the tool you supply. One note specific to MSI: embala's
`.msi` is a CFB v4 file that **osslsigncode cannot parse**, so use **jsign** or
**signtool** for the `msi` format. Full details, tool compatibility, and honest
expectations about what signing actually clears are in [[Code-Signing]].
