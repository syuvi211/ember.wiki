<html><head></head><body><h1>ember</h1>
<p><strong>ember</strong> is an AUR helper and <code>pacman</code> wrapper for Arch Linux. It installs, upgrades, removes and searches packages from both the official repositories and the Arch User Repository (AUR) through a single interface.</p>
<p>It is a single Ruby script that only uses the Ruby standard library. <code>emb</code> is a shorthand for <code>ember</code> and behaves identically.</p>
<pre><code>$ emb install konsole lunar-client
</code></pre>
<hr>
<h2>Contents</h2>
<ul>
<li><a href="#features">Features</a></li>
<li><a href="#requirements">Requirements</a></li>
<li><a href="#installation">Installation</a></li>
<li><a href="#quick-start">Quick start</a></li>
<li><a href="#commands">Commands</a></li>
<li><a href="#options">Options</a></li>
<li><a href="#pacman-style-flags">Pacman-style flags</a></li>
<li><a href="#how-it-works">How it works</a></li>
<li><a href="#reviewing-pkgbuilds">Reviewing PKGBUILDs</a></li>
<li><a href="#examples">Examples</a></li>
<li><a href="#files-and-environment">Files and environment</a></li>
<li><a href="#troubleshooting">Troubleshooting</a></li>
<li><a href="#author">Author</a></li>
</ul>
<hr>
<h2>Features</h2>
<ul>
<li>One interface for the official repositories and the AUR</li>
<li>Every transaction is shown as a table with versions and sizes before anything changes</li>
<li>Recursive AUR dependency resolution, with runtime and build dependencies tracked separately</li>
<li>Live progress list while building, with full logs written to disk</li>
<li>Build-only dependencies are removed again afterwards</li>
<li>Optional PKGBUILD review before anything is built</li>
<li>Built packages are cached, so a declined or failed transaction does not rebuild everything</li>
<li>Colour output that respects <code>NO_COLOR</code> and non-terminal output</li>
<li>Also understands pacman-style flags (<code>-S</code>, <code>-Syu</code>, ...) for people who prefer them</li>
</ul>
<hr>
<h2>Requirements</h2>

Requirement | Why
-- | --
Arch Linux (or an Arch-based distribution) | ember wraps pacman
Ruby | ember is a Ruby script, no gems needed
base-devel and git | needed to build AUR packages with makepkg
sudo, doas or syca | used whenever elevated privileges are needed


<hr>
<h2>Troubleshooting</h2>
<p><strong><code>Do not run ember as root</code></strong>
Run ember as your normal user. It asks for privileges through <code>sudo</code>, <code>doas</code> or <code>syca</code> when needed.</p>
<p><strong><code>sudo, doas or syca is required</code></strong>
Install one of them. ember uses the first one it finds, in the order <code>syca</code>, <code>sudo</code>, <code>doas</code>.</p>
<p><strong><code>doas needs 'persist' in /etc/doas.conf</code></strong>
Add the <code>persist</code> option to your <code>doas</code> rule so ember can keep your authentication alive during long builds.</p>
<p><strong><code>'git' not found</code> or <code>'makepkg' not found</code></strong>
Install the build tools:</p>
<pre><code>sudo pacman -S --needed base-devel git
</code></pre>
<p><strong><code>Unable to locate package ... in the repos or the AUR</code></strong>
The name was not found in either place. If your databases are out of date, run <code>emb update</code> first. Use <code>emb search &lt;term&gt;</code> to find the right name.</p>
<p><strong><code>Databases were refreshed but nothing was upgraded</code></strong>
You declined the upgrade after the databases were refreshed. Run <code>emb</code> again before installing anything else, to avoid a partial upgrade.</p>
<p><strong>A build failed</strong>
The last lines of the output are printed. The full log is in <code>~/.cache/ember/logs/</code>. Run the same command with <code>--verbose</code> to see everything live.</p>
<p><strong>Package versions in the cache look stale</strong>
Run <code>emb clean</code> to empty the caches.</p>
<hr>
<h2>Author</h2>
<p>Written by Rachel Litjens.</p></body></html># ember

**ember** is an AUR helper and `pacman` wrapper for Arch Linux. It installs, upgrades, removes and searches packages from both the official repositories and the Arch User Repository (AUR) through a single interface.

It is a single Ruby script that only uses the Ruby standard library. `emb` is a shorthand for `ember` and behaves identically.

```
$ emb install konsole lunar-client
```

---

## Contents

- [[Features](https://github.com/syuvi211/ember/wiki/_new#features)](#features)
- [[Requirements](https://github.com/syuvi211/ember/wiki/_new#requirements)](#requirements)
- [[Installation](https://github.com/syuvi211/ember/wiki/_new#installation)](#installation)
- [[Quick start](https://github.com/syuvi211/ember/wiki/_new#quick-start)](#quick-start)
- [[Commands](https://github.com/syuvi211/ember/wiki/_new#commands)](#commands)
- [[Options](https://github.com/syuvi211/ember/wiki/_new#options)](#options)
- [[Pacman-style flags](https://github.com/syuvi211/ember/wiki/_new#pacman-style-flags)](#pacman-style-flags)
- [[How it works](https://github.com/syuvi211/ember/wiki/_new#how-it-works)](#how-it-works)
- [[Reviewing PKGBUILDs](https://github.com/syuvi211/ember/wiki/_new#reviewing-pkgbuilds)](#reviewing-pkgbuilds)
- [[Examples](https://github.com/syuvi211/ember/wiki/_new#examples)](#examples)
- [[Files and environment](https://github.com/syuvi211/ember/wiki/_new#files-and-environment)](#files-and-environment)
- [[Troubleshooting](https://github.com/syuvi211/ember/wiki/_new#troubleshooting)](#troubleshooting)
- [[Author](https://github.com/syuvi211/ember/wiki/_new#author)](#author)

---

## Features

- One interface for the official repositories and the AUR
- Every transaction is shown as a table with versions and sizes before anything changes
- Recursive AUR dependency resolution, with runtime and build dependencies tracked separately
- Live progress list while building, with full logs written to disk
- Build-only dependencies are removed again afterwards
- Optional PKGBUILD review before anything is built
- Built packages are cached, so a declined or failed transaction does not rebuild everything
- Colour output that respects `NO_COLOR` and non-terminal output
- Also understands pacman-style flags (`-S`, `-Syu`, ...) for people who prefer them

---

## Requirements

| Requirement | Why |
| --- | --- |
| Arch Linux (or an Arch-based distribution) | ember wraps `pacman` |
| Ruby | ember is a Ruby script, no gems needed |
| `base-devel` and `git` | needed to build AUR packages with `makepkg` |
| `sudo`, `doas` or `syca` | used whenever elevated privileges are needed |

If you use `doas`, `persist` must be enabled in `/etc/doas.conf`, otherwise ember cannot keep its authentication alive during long builds.

```
sudo pacman -S --needed ruby base-devel git
```

> **Note:** ember must **not** be run as root. It calls your privilege tool whenever it needs it, and `makepkg` refuses to run as root anyway.

---

## Installation

Put the script somewhere in your `PATH` and make it executable:

```
sudo install -Dm755 ember /usr/local/bin/ember
```

Create the `emb` shorthand as a symbolic link to the same program:

```
sudo ln -s /usr/local/bin/ember /usr/local/bin/emb
```

Optionally install the manual page:

```
sudo install -Dm644 ember.8 /usr/local/share/man/man8/ember.8
```

Check that everything works:

```
ember --version
man ember
```

---

## Quick start

| I want to... | Command |
| --- | --- |
| Update the system and all AUR packages | `emb` |
| Install a package | `emb install <package>` |
| Remove a package | `emb remove <package>` |
| Search the repos and the AUR | `emb search <term>` |
| Install a local package file | `emb local <file.pkg.tar.zst>` |
| List installed packages | `emb list` |
| Empty all caches | `emb clean` |

---

## Commands

### `(none)`, `update`, `upgrade`

Refreshes the package databases with `pacman -Sy`, then upgrades all repository packages and all installed AUR packages whose version in the AUR is newer (compared with `vercmp`). Repository and AUR upgrades are shown in one table and confirmed together.

### `install`, `ins`, `add`

Installs packages from the repositories or the AUR. Packages that are already installed are skipped. If a name cannot be found in either place, nothing is installed. The databases are **not** refreshed. For a combined refresh, upgrade and install, see [[Pacman-style flags](https://github.com/syuvi211/ember/wiki/_new#pacman-style-flags)](#pacman-style-flags).

### `local`

Installs local package files (`*.pkg.tar.*`). Files are checked first, and anything pacman would pull in from the repositories is shown in the table.

### `remove`, `rm`, `uninstall`, `del`

Removes packages. Afterwards the dependencies that became unused are listed, and a separate question asks whether they should be removed as well.

### `purge`

Like `remove`, but also removes configuration backup files, as `pacman -Rn` does.

### `search`, `s`, `find`

Searches the repositories and the AUR.

- Several terms must all match
- Terms are treated as regular expressions where possible, and matches are highlighted
- Installed packages are marked
- AUR results show their votes and whether they are flagged out of date
- At most 30 AUR results are shown, ordered by votes

### `clean`

Shows the size of every cache and, after confirmation, empties them: the built AUR packages, the AUR sources, the build logs and the package cache of `pacman`.

### `list`

Creates a list of all installed packages. Can be used to search for installed packages.

### `help`, `version`

Show a short usage summary or print the version.

---

## Options

| Option | Description |
| --- | --- |
| `-y`, `--yes` | Assume yes at every prompt. `--assume-yes` and `--noconfirm` work too |
| `--keep-deps` | Do not remove AUR build dependencies after building |
| `--review` | Read every PKGBUILD in your pager before anything is built |
| `--verbose` | Show the full build and install output as it happens |
| `-h`, `--help` | Show the usage summary and exit |
| `-v`, `--version` | Print the version and exit |

### Prompts

Prompts are answered with the keyboard:

- `y` and `n` move the highlighted letter between **Y** and **N**
- Tab, space and the left and right arrow keys toggle it as well
- Enter confirms the highlighted choice
- Ctrl-C aborts

---

## Pacman-style flags

The commands above are ember's main interface. As a side feature, ember also understands the pacman-style flags, so muscle memory from `pacman` keeps working.

| Flag | Same as |
| --- | --- |
| `-S <pkg>` | `install <pkg>` |
| `-Syu` | `update` |
| `-U <file>` | `local <file>` |
| `-R <pkg>` | `remove <pkg>` |
| `-Q` | `list` |

`-S`, `-Sy`, `-Su` and `-Syu` can also be combined with package names:

| Command | Refreshes databases | Upgrades system | Installs packages |
| --- | :---: | :---: | :---: |
| `emb -S <pkg>` | | | ✔ |
| `emb -Sy` | ✔ | | |
| `emb -Sy <pkg>` | ✔ | | ✔ |
| `emb -Su` | | ✔ | |
| `emb -Su <pkg>` | | ✔ | ✔ |
| `emb -Syu` | ✔ | ✔ | |
| `emb -Syu <pkg>` | ✔ | ✔ | ✔ |

When `-Syu` or `-Su` is given packages, the upgrades and the new packages are shown in **one table** and confirmed **together**.

> **Partial upgrades:** as with `pacman`, installing packages after a database refresh without upgrading (`-Sy <pkg>`) can leave your system partially upgraded. Prefer `-Syu <pkg>`.

---

## How it works

### Package lookup

Packages are looked up in the official repositories first. Anything not found there is looked up in the AUR. Dependencies are resolved recursively: those available in the repositories are installed with `pacman`, and the remaining ones are built from the AUR first.

### Building

Packages are built with `makepkg` inside the cache directory, and the output is hidden. A live progress list shows every package and what it is currently doing, such as downloading sources, compiling, packaging or installing. The complete output of each step is written to a log file, and the last lines are printed if a step fails.

Use `--verbose` to see the raw output instead.

### Build dependencies

Build dependencies that were only needed for building, and that nothing else on the system requires, are removed again once everything is installed. Use `--keep-deps` to keep them.

### Install order

- Packages that other AUR packages depend on are installed **as soon as they are built**, because the next build needs them
- The remaining packages, together with any repository packages that were not needed for building, are collected and installed after **one final confirmation** that lists everything
- If that confirmation is declined, nothing from the final batch is installed
- The built packages stay in the cache, so the next run does not rebuild them

---

## Reviewing PKGBUILDs

AUR packages are built from scripts written by other users, so it is a good habit to read them first.

```
emb install --review lunar-client
```

Before anything is upgraded, installed or built, ember opens every AUR `PKGBUILD` and any `*.install` scripts in your pager and asks whether to continue.

- This also applies to packages that are already cached
- The version that was reviewed is the version that gets built
- This question is **not** skipped by `-y`

---

## Examples

Update the system and all AUR packages:

```
emb
```

Install a repository package and an AUR package together:

```
emb install konsole lunar-client
```

Read the build scripts before installing an AUR package:

```
emb install --review lunar-client
```

Install a package without any prompts:

```
emb install -y konsole
```

Keep the AUR build dependencies:

```
emb install --keep-deps lunar-client
```

Remove a package and then choose whether to remove its dependencies:

```
emb remove konsole
```

Search the repositories and the AUR:

```
emb search terminal emulator
```

Install a package file you built or downloaded yourself:

```
emb local ./some-package-1.0-1-x86_64.pkg.tar.zst
```

Empty all caches:

```
emb clean
```

Pacman-style: refresh the databases, update the system and install a package in one go:

```
emb -Syu konsole
```

---

## Files and environment

### Files

| Path | Contents |
| --- | --- |
| `~/.cache/ember/pkg/` | Built AUR packages. A package is reused when its version matches the one in the AUR |
| `~/.cache/ember/build/` | Git clones of AUR packages and their downloaded sources |
| `~/.cache/ember/logs/` | Logs of builds, installs and cleanups, one file per step |
| `/var/cache/pacman/pkg/` | `pacman` package cache for repository packages, also emptied by `clean` |

### Environment variables

| Variable | Description |
| --- | --- |
| `XDG_CACHE_HOME` | Base directory of the cache. Defaults to `~/.cache` |
| `PAGER` | Pager used by `--review`. Defaults to `less` |
| `NO_COLOR` | If set, colours are disabled. Colours are also disabled when the output is not a terminal |

---

## Troubleshooting

**`Do not run ember as root`**
Run ember as your normal user. It asks for privileges through `sudo`, `doas` or `syca` when needed.

**`sudo, doas or syca is required`**
Install one of them. ember uses the first one it finds, in the order `syca`, `sudo`, `doas`.

**`doas needs 'persist' in /etc/doas.conf`**
Add the `persist` option to your `doas` rule so ember can keep your authentication alive during long builds.

**`'git' not found` or `'makepkg' not found`**
Install the build tools:

```
sudo pacman -S --needed base-devel git
```

**`Unable to locate package ... in the repos or the AUR`**
The name was not found in either place. If your databases are out of date, run `emb update` first. Use `emb search <term>` to find the right name.

**`Databases were refreshed but nothing was upgraded`**
You declined the upgrade after the databases were refreshed. Run `emb` again before installing anything else, to avoid a partial upgrade.

**A build failed**
The last lines of the output are printed. The full log is in `~/.cache/ember/logs/`. Run the same command with `--verbose` to see everything live.

**Package versions in the cache look stale**
Run `emb clean` to empty the caches.

---

## Author

Written by Rachel Litjens.