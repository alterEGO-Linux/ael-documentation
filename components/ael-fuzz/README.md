# AEL//fuzz

## Application icons

`--show-icon` asks the TUI to resolve `meta.icon` through the usual XDG icon
directories and draw a small true-colour preview before `display`:

```sh
ael-fuzz --applications --show-icon --show-meta description,path
```

PNG, JPEG, WebP, and SVG icons are supported. The preview uses Unicode
half-block cells rather than a Kitty/Sixel escape protocol, so it also works in
terminals such as Alacritty. Candidates without a usable `meta.icon` retain the
same indentation and simply show no image.

A fast, frontend-neutral selection pipeline for shell scripts, TUIs, web
applications, Quickshell, editors, and future AEL components.

Version 0.17 keeps four independent stages:

```text
Input -> Matcher -> Frontend -> Output
```

- Plain, JSON, JSONL, and TOML input adapters
- Arbitrary JSON field mapping with `--value-field` and `--display-fields`
- One universal `Candidate` schema
- In-process fuzzy matching with no required service
- A built-in `applications` input add-on
- Value, display, metadata-field, path, JSON, TOML, and semantic open outputs
- A Ratatui/Crossterm terminal frontend
- A full Quickshell frontend for every input and output composition
- Compact one-row results with opt-in metadata rows
- Bundled and user-configurable input/output add-ons

See [`docs/architecture.md`](docs/architecture.md) for the boundaries between
the stages and the rules for future add-ons.

## Install

```bash
./install.sh
```

This installs `ael-fuzz` to `~/.local/bin` and copies its graphical frontend to
`${XDG_CONFIG_HOME:-$HOME/.config}/quickshell/ael-fuzz` (with the default XDG location if unset or relative). No daemon or systemd service is required.

When upgrading from 0.10 or earlier, stop the obsolete user service once:

```bash
systemctl --user disable --now ael-fuzzd.service
```

## Configuration

The configuration root is `${XDG_CONFIG_HOME:-$HOME/.config}/ael/ael-fuzz` (a relative XDG_CONFIG_HOME is ignored).

```text
ael-fuzz/
├── config.toml
├── addons.toml
├── mimes.toml
├── addons/
├── data/
└── private/
    ├── config.toml
    ├── addons.toml
    ├── mimes.toml
    ├── addons/
    └── data/
```

The installer replaces distributed configuration files and synchronizes distributed `addons/` and `data/`, removing obsolete entries there. Keep all personal changes under `private/`, which is preserved on reinstall. `AEL_HOME` is not required.

Application preferences follow this precedence: explicit CLI arguments > private configuration > distributed configuration > compiled defaults. For example, in `private/config.toml`:

```toml
[general]
frontend = "quickshell"
limit = 2000

[display]
show_icon = true
show_meta = ["description", "path"]

[preview]
window = "right:60%"
```

Only specify settings you want to override. Use `--no-show-icon` and `--no-show-meta` to disable inherited display preferences. Headless mode ignores inherited display preferences.

### Diagnostics

| Command | Purpose |
|---|---|
| `ael-fuzz --config-dir` | Print the resolved configuration root |
| `ael-fuzz --show-config` | Print effective application preferences as TOML |
| `ael-fuzz --check-config` | Check configuration files, definitions and addon availability |
| `ael-fuzz --list-addons` | List registered add-ons, origins and availability |

`--check-config` returns 1 for errors and 0 when there are no errors (warnings may remain). It does not execute handlers or add-ons. It does not guarantee that every preview setting or MIME handler executable is usable.

### Upgrading from v0.16.x or earlier

Version 0.17 introduces breaking configuration changes. Back up your existing configuration before updating and reinstalling:

```bash
git pull
./install.sh
```

Transfer personal settings manually into the new `private/` directory. Legacy locations may include `~/.ael/.config/ael-fuzz`, `~/.config/ael-fuzz`, and other previously configured XDG locations.

| Legacy content | New destination |
|---|---|
| `[open]` settings from `config.toml` | `private/mimes.toml` |
| Individual add-on TOML files | `private/addons.toml` |
| Personal executable scripts | `private/addons/` |
| Personal candidate data | `private/data/` |

Convert old add-on definitions by replacing `kind = "output"` and `name = "launcher"` with a table header `[output.launcher]`, retaining the command and payload fields. For input definitions use `[input.NAME]`. Review explicit executable paths and preserve executable permissions. Bundled definitions need not be copied unless customized.

Run `ael-fuzz --check-config` and `ael-fuzz --list-addons`, then test your personal workflows before archiving old files. No automatic migration is performed.

## Plain input

Plain input treats every non-empty line as one candidate:

```bash
choice="$(printf '%s\n' firefox chromium thunar | ael-fuzz)"
printf 'Selected: %s\n' "$choice"
```

The terminal interface reads the list, lets the user search and select, and
writes only the selected value to stdout:

```text
Selected: firefox
```

Use arrows or the mouse wheel to navigate, Page Up/Page Down to jump, Enter to
select, and Escape or Ctrl-C to cancel. The query editor supports insertion,
Backspace, Delete, Home, End, and pasted text.

By default, each candidate occupies one row containing only `display`. Request
metadata fields when more context is useful:

```bash
ael-fuzz --applications --show-meta description,path
```

The selected fields share a second row in the requested order. Dotted metadata
paths such as `package.name` are supported.

## Input and output add-ons

An input add-on produces normalized candidates and may recommend a default
output. An explicit `--output` always overrides that recommendation.

The bundled `ls` input lists the non-hidden entries in the current directory.
It is also the default when stdin is an interactive terminal:

```bash
ael-fuzz
```

The long form exposes the underlying composition:

```bash
ael-fuzz --input-addon ls --output open
```

Override the input add-on's default to inspect the selected record instead:

```bash
ael-fuzz --ls --output path
```

List all discovered add-ons with `ael-fuzz --list-addons`.

### Configured input add-on

Register personal input add-ons in `private/addons.toml` under the configuration root. An input command writes candidates to stdout in a standard input format:

```toml
[input.project-files]
command = ["fd", "--type", "f", "."]
format = "plain"
default_output = "open"
```

```bash
ael-fuzz --input-addon project-files
```

Commands are argument arrays, not shell strings. Use a wrapper script for pipes or redirections.

### Configured output add-on

An output command receives one selected candidate through stdin. The `payload` can be `json` (default), `value`, `display`, or `path`:

```toml
[output.copy-path]
command = ["wl-copy"]
payload = "path"
```

```bash
ael-fuzz --ls --output copy-path
```

### Discovery precedence

Distributed definitions live in `addons.toml`; personal definitions live in `private/addons.toml`. A private definition replaces the entire distributed definition with the same kind and name. Built-in names remain reserved.

Bare executable names resolve in the defining layer's `addons/` directory, then the distributed `addons/` directory (for private definitions), then PATH. Absolute paths remain unchanged; explicit relative paths resolve relative to the defining TOML file. Only the executable (the first command argument) is resolved. Scripts must be executable. Missing executables remain registered but unavailable.

The installer bundles `launcher`, `mime`, and `file-path` output add-ons. Use `--list-addons` to inspect their payloads and availability.

## JSON input

JSON accepts a top-level array:

```json
[
  "firefox",
  {
    "value": "thunar.desktop",
    "display": "Files",
    "meta": { "icon": "thunar" }
  }
]
```

It also accepts the wrapped form `{ "items": [...] }`:

```bash
ael-fuzz --input json --query files --output json < candidates.json
```

### Arbitrary JSON records

Version 0.13 can consume ordinary JSON objects without first converting them to
the canonical AEL//fuzz schema. `--value-field` chooses the stable selection
value and `--display-fields` composes the first TUI row from one or more fields:

```json
[
  {
    "tag": "0010,0010",
    "name": "Patient's Name",
    "keyword": "PatientName",
    "vr": "PN",
    "vm": "1",
    "retired": false
  }
]
```

```bash
ael-fuzz --input json \
  --value-field tag \
  --display-fields name,vr \
  --show-meta keyword,vm < dicom-tags.json
```

The first row is composed from `name` and `vr`; the second row shows `keyword`
and `vm`. The complete original JSON object is preserved as `meta`, including
the fields already used for value and display. Dotted paths are supported in
field mappings, for example `--value-field dicom.tag`.

Selecting the example above returns `0010,0010` by default. To project a
metadata field instead, use `--output-field`:

```bash
ael-fuzz --input json \
  --value-field tag \
  --display-fields name,vr \
  --output-field meta.vr < dicom-tags.json
```

This returns `PN`. `--output-field` accepts `value`, `display`, or a dotted
`meta.<path>` and is separate from action outputs such as `--output open`.

When an input supplies only `value`, the matcher also returns that value as
`display`. Selecting `firefox` from a plain list with `--output json` therefore
returns both fields:

```json
{
  "value": "firefox",
  "display": "firefox",
  "score": 0,
  "positions": [],
  "meta": {}
}
```

## JSON Lines input

Each non-empty line is independently decoded:

```text
"firefox"
{"value":"thunar.desktop","display":"Files","meta":{"icon":"thunar"}}
```

```bash
ael-fuzz --input jsonl --query fire < candidates.jsonl
```

## TOML input

TOML uses `[[items]]` tables:

```toml
[[items]]
value = "firefox.desktop"
display = "Firefox"

[items.meta]
path = "/usr/share/applications/firefox.desktop"
icon = "firefox"
```

```bash
ael-fuzz --input toml --query fire --output toml < candidates.toml
```

## Applications input

Applications are supplied by a built-in input add-on rather than by the
matching core:

```bash
ael-fuzz --input-addon applications --query fire --output json
```

The convenience alias is shorter:

```bash
ael-fuzz --applications --query fire --output json
```

The CLI scans XDG application directories when requested. User entries take
precedence over system entries, and newly installed applications are visible on
the next invocation without restarting a service.

## Output adapters

The TUI sends its selected record to the configured output adapter:

```bash
ael-fuzz --applications --query libreoffice --output value
ael-fuzz --applications --query libreoffice --output display
ael-fuzz --applications --query libreoffice --output json
ael-fuzz --applications --query libreoffice --output toml
```

Programmatic frontends use headless mode. Without `--select`, it returns the
whole ranked set; with `--select`, it returns only that result:

```bash
ael-fuzz --frontend headless --applications --query libreoffice --output json

# Return only the third ranked record as JSON.
ael-fuzz --frontend headless --applications \
  --query libreoffice --select 2 --output json
```

The `open` adapter receives the selected record directly. Applications use
`gio launch` on their `.desktop` file; other files, directories, and URLs use
configured handlers and finally the fallback handler:

```bash
ael-fuzz --applications --query firefox --output open
ael-fuzz --ls --output open
```

`--applications` recommends `open` by default, so the explicit output is usually
not necessary. No handler is executed through a shell.

### Open handlers

`open` loads distributed `mimes.toml` and personal `private/mimes.toml`. Private handler keys override distributed keys, which override compiled defaults. Put personal handlers in `private/mimes.toml`, for example:

```toml
[open]
fallback = ["xdg-open", "{path}"]
directory = ["ranger", "{path}"]

[open.extension]
txt = ["vim", "{path}"]
md = ["vim", "{path}"]
pdf = ["zathura", "{path}"]

[open.mime]
"image/*" = ["imv", "{path}"]
```

Extension rules are checked before MIME rules. Exact MIME matches beat wildcard
rules such as `image/*`. Directories use `open.directory` when configured and
otherwise use `open.fallback`. A handler that omits `{path}` automatically
receives the selected target as its final argument.

`.desktop` files are deliberately special: built-in `open` launches them with
`gio launch`. To treat one as ordinary text instead, use an explicit output
add-on such as `--output vim`.

## Quickshell frontend

Add `--frontend quickshell` to use the graphical interface with the same input,
matching, preview, and output stages as the TUI:

```bash
ael-fuzz --frontend quickshell --applications \
  --show-icon --show-meta description,path
```

It is not limited to applications. For example:

```bash
ael-fuzz --frontend quickshell --ls \
  --preview 'file {}; echo; ls -la {}' \
  --preview-window right:45%
```

The CLI starts one private Quickshell session and waits for a selection. The
candidate set remains fixed for that session, each edited query is ranked by
the Rust core, and the final selection is sent through the normal output
adapter. Escape or Ctrl-C cancels without producing output.

Preview controls match the TUI: Alt+Up/Down scrolls by one line,
Alt+Page Up/Page Down scrolls by a page, and Ctrl+P toggles the pane.

## Local matching

The TUI retains normalized candidates in its own process and calls
`ael-fuzz-core` whenever the query changes. No socket, session, or background
service participates in ordinary selection.

## Build on Arch Linux

```bash
sudo pacman -S --needed rust rsync
cargo build --release
cargo test --workspace
```

## Workspace

| Crate | Responsibility |
|---|---|
| `ael-fuzz-core` | Matching, ranking, stable tie-breaking |
| `ael-fuzz-cli` | Inputs, TUI/Quickshell/headless frontends, and output orchestration |

The former daemon, protocol, and systemd unit are preserved under
`archive/ael-fuzzd-0.10.0/` and are excluded from the active workspace.
