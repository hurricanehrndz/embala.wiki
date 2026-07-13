# pkg (macOS .pkg)

The `pkg` format builds a **flat product-archive `.pkg`** that installs a file
tree onto a Mac. embala authors the archive directly — the same shape Apple's
`productbuild` emits — so you can build a `.pkg` on **any OS**, no macOS host or
Xcode tooling required.

The honest scope up front: a `.pkg` here is a plain file-drop installer. It lays
your files down under an install location and records a receipt so the system
knows they're there. It runs **no scripts**, and macOS ships **no uninstaller**
for it — embala adds none either. If you need install-time logic or a
double-click uninstall, this format is the wrong tool; see
[Limitations](#limitations).

## What you get

A single artifact named `<name>-<version>.pkg` (from `[package].name` and
`[package].version`). Installing it copies the payload tree under your
`install-location` — which **must be an absolute path** — and writes a receipt
under your `[package].identifier` so `pkgutil` can report and later forget it.

Two ways to install:

| How | Command |
|---|---|
| Double-click | Opens the standard macOS **Installer.app** GUI. |
| Scripted | `sudo installer -pkg hello-1.0.0.pkg -target /` |

`-target /` installs into the local system domain (the default), which is why
it needs `sudo`.

The standard Installer wizard, opened on macOS 26:

![Installer.app showing the package](images/pkg-installer.png)

## Payload facts

Every file in the archive is normalized the same way, regardless of the machine
that built it:

| Fact | Behavior |
|---|---|
| Ownership | Fixed **`root:wheel`** (uid 0, gid 0) on every file and directory. |
| File mode | Derived from the **source file's exec bit**: executable source → `0755`, otherwise `0644`. |
| Apple Silicon | Installs **without Rosetta**. The archive declares both `x86_64` and `arm64` host architectures, so Installer never assumes an Intel-only payload. |
| Relocatable | No — the payload always lands at `install-location`. |

Because ownership, timestamps, and ordering are all pinned, the build is
**deterministic**: the same inputs produce a byte-identical `.pkg`.

## Installing into the user's home (`enable-user-home`)

By default a `.pkg` installs into the system domain and needs `sudo`. Set
`enable-user-home = true` and the package **also** becomes installable into the
user's home domain — no `sudo` required:

```shell
installer -pkg hello-1.0.0.pkg -target CurrentUserHomeDirectory
```

This adds the `CurrentUserHome` domain to the package; the system-domain
(`-target /`) install still works as before. Its primary use is **user-scope
and test installs** — installing without elevation, e.g. in CI or a throwaway
account, then tearing it back down.

## Config

The `[pkg]` section of `embala.toml`:

| Field | Required | Meaning |
|---|---|---|
| `files` | yes | Payload entries. Each is `{ src, dest }`: `src` is relative to the config file's directory; `dest` is the `/`-separated path **relative to `install-location`**. |
| `install-location` | yes | Absolute path the payload installs under (e.g. `/usr/local`). Must start with `/`, or the build fails. |
| `enable-user-home` | no | `false` by default. When `true`, allows the sudo-free `CurrentUserHomeDirectory` install described above. |

```toml
[package]
name = "hello"
version = "1.0.0"
identifier = "com.example.hello"
display-name = "Hello"
# ...

[pkg]
install-location = "/usr/local"
enable-user-home = true
files = [
  { src = "dist/hello", dest = "bin/hello" },
  { src = "dist/README", dest = "share/hello/README" },
]
```

With the config above, `dist/hello` (executable) installs to
`/usr/local/bin/hello` mode `0755`, owned `root:wheel`; `README` to
`/usr/local/share/hello/README` mode `0644`. Intermediate directories
(`bin`, `share`, `share/hello`) are created for you.

Payload rules enforced at build time:

- `dest` must be a relative path with no empty or `..` segments.
- No two files may share a `dest`, and a `dest` can't be both a file and the
  parent directory of another `dest`.
- At least one file is required.

The Installer window title comes from `[package].display-name`.

## Signing

A finished `.pkg` can be signed by adding a `[sign.macos]` command — embala
signs the archive after building it. See **[[Code-Signing]]** for the command,
tool notes, and what Gatekeeper actually does with the result.

## Limitations

These are deliberate scope decisions, not defects:

- **No install scripts.** There are no preinstall or postinstall hooks — the
  package is payload-only and declares that it runs no scripts. If your install
  needs to run code, this format won't do it.
- **Single component, non-relocatable.** One payload, one fixed install
  location. No multi-component choices, no user-relocatable install path.
- **No uninstaller.** macOS has no native uninstall for a `.pkg`, and embala
  adds nothing on top. Uninstalling is manual: remove the installed files, then
  forget the receipt so `pkgutil` no longer reports the package.

  System-domain install (`-target /`):

  ```shell
  sudo rm -rf /usr/local/bin/hello /usr/local/share/hello
  sudo pkgutil --forget com.example.hello
  ```

  Home-domain install (`-target CurrentUserHomeDirectory`) — no `sudo`. The
  install prefixes `install-location` with your home directory (so the example
  above lands under `~/usr/local`), and the receipt lives on the user volume:

  ```shell
  rm -rf ~/usr/local/bin/hello ~/usr/local/share/hello
  pkgutil --volume ~ --forget com.example.hello
  ```

  Adapt the `rm` paths to your own `install-location` and `dest` entries.
  `pkgutil --pkg-info <identifier>` (add `--volume ~` for a home install) lists
  what a receipt covers if you need to check before removing.

## See also

- [[Getting-Started]] — building your first artifact.
- [[Configuration-Reference]] — the full `embala.toml` schema.
- [[Code-Signing]] — signing the finished `.pkg`.
- [[App-Bundle]] and [[MSI]], [[Setup-Exe]], [[Nupkg]] — the other output
  formats.
