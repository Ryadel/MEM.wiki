`mem-toolbox` gives your agent a shared memory of tooling: which command-line tool, library or runtime to use for a given task, and whether it is actually installed on the machine the agent is running on. It ships an opinionated catalogue for media, documents and data, lets your project override it with its own entries, and keeps per-machine availability in separate per-host files, so one developer's setup never misleads another developer's agent. It is read-only by default, and the only thing it may ever install is a package into a dedicated agent environment, after you approve it.

| | |
|---|---|
| **Version** | 1.0.2 |
| **Commands** | `MEM TOOLS`, `MEM TOOLS CHECK` |
| **Executable content** | No. Every file it ships is Markdown that the agent reads |
| **External actions** | Yes, exactly one kind: an approved package install into a dedicated agent environment |
| **Requirements** | None for the extension itself. Library entries need their runtime: Python 3.11+ or Node 22+ |

## Why it exists

Without it, an agent re-derives the same two answers every session. Which tool should resize this image, or turn this data into a PDF? Is that tool even installed here, and where? It probes, it asks you again, it proposes a tool you already said no to last week, and when it finally finds a path it writes it down wherever it can: a catalogue page, `references/`, a daily log.

`mem-toolbox` keeps those two answers apart, and that separation is the point of the extension:

- **Which tool a project uses** is portable knowledge. It belongs in the repository and is the same on every machine.
- **Whether a tool exists at a given path** is true of one machine only. It lives in a per-host file, stamped with the host and the date.

The knowledge base is committed and shared. If "ffmpeg is available" were recorded as a plain fact, an agent on a colleague's machine would read it, skip asking, and fail. So availability is always tied to a host, and an observation made on another machine is treated as a hint about what to try, never as proof.

Absence is recorded too. A tool that is missing, or one you declined, is a persistent answer: the agent does not re-probe or re-ask about it every session.

## How it works

### Three catalogues, two layers

| Catalogue | Answers | Layer |
|---|---|---|
| `catalog/` | which tool to use for a task | base: distributed with MEM, updated with the extension |
| `custom/tools/` | which tool **this project** uses | custom: yours |
| `custom/installed/<host>.md` | what exists **on this host**, and where | custom: one file per machine |

Precedence is **custom wins**: a project entry overrides a catalogue entry, and the agent says so the first time it relies on the override in a session. This is deliberately the opposite of [mem-commands](mem-commands). A catalogue entry is reference data; a local entry is closer to the truth about this project and this machine, so overriding it is a correction, not a hijack.

### Looking up a tool

Catalogues are keyed by **capability**, not by tool name, because the question always starts from a task ("resize an image", "create a PDF"), not from a filename like `imagemagick.md`. A capability can have both CLI and library candidates; they compete in one list, in preference order.

Before an operation that needs a tool or library, the agent:

1. reads `custom/index.md`, then `catalog/index.md` and the sub-index for the task's domain, and picks a candidate;
2. reads the host file for that candidate and acts on its status:

| Status in the host file | What the agent does |
|---|---|
| `confirmed` | Uses the recorded path and invocation. Re-probes first when the operation is destructive, or the verification is old |
| `outdated` | Uses it if it works, and says once per session that it is below the entry's minimum version |
| `unavailable` or `declined` | Does not ask again. Offers the next candidate |
| no section yet | Probes the tool and records the result |

3. for a library, does the same for its runtime first, then for the library inside the agent environment;
4. if no catalogue has a candidate, asks you. If you agree on a tool, it writes the project entry (with your confirmation) and then the host entry.

### Libraries, runtimes and agent environments

"Create a PDF" can be answered by the `typst` CLI or by the Python library ReportLab, so libraries are first-class entries. A library is looked up in two steps: its runtime (`python` or `node`, each with a minimum version), then the library inside that runtime's **agent environment**. Library probes use the environment's own interpreter, not whatever is first on `PATH`: Python checks that the import works and reads the installed version from package metadata; Node uses `npm ls` against the environment folder. Entries record the `package` name separately from the `import` name, because they often differ (`Pillow` imports as `PIL`, `python-docx` as `docx`), and guessing one from the other is how a probe reports a present library as missing.

The agent keeps **one environment per runtime, per machine**, never one per project. The first time a runtime is needed on a host, it asks whether that environment should be dedicated or the system interpreter, never presets the answer, and states the trade-offs every time it asks:

| | Dedicated | System |
|---|---|---|
| Every project on this host shares the same tools and versions | yes | yes |
| Isolated from the OS and other software | yes | no |
| Needs admin rights | no | often |
| Undone by | deleting one folder | uninstalling package by package |
| The agent may install into it, with approval | yes | no, it only proposes |

The first row is the same in both columns on purpose: sharing across projects comes from having one environment per host, not from using the system interpreter. A dedicated environment lives under your tools root, in `envs/python-<X.Y>/` (a venv, tied to one interpreter version) or `envs/node/` (an npm prefix folder). Note that Debian 12 and later, Ubuntu and Homebrew mark the system Python as externally managed (PEP 668), which refuses `pip install` outside a venv; the agent says so when it asks.

### Where tools live on disk

Portable tools are usually archives someone unpacked, and their folder names bury the tool name behind a prefix and a version. The extension proposes a two-segment layout under your tools root:

```text
<tools root>/
  <tool-id>/
    <version>[-<variant>][-<target>]/
```

| Unpacked as | Becomes |
|---|---|
| `oxipng-10.1.1-x86_64-pc-windows-msvc` | `oxipng/10.1.1-x86_64-pc-windows-msvc` |
| `vips-dev-8.18` | `vips/8.18-dev` |
| `ffmpeg-9.0.1-essentials_build` | `ffmpeg/9.0.1-essentials` |

The first segment is the catalogue id, so a directory listing maps straight onto catalogue entries. Several versions coexist, and an upgrade adds a folder instead of overwriting one, so rolling back is a path change. The payoff is a concrete proposal: instead of "you could install ffmpeg", the agent tells you which folder to unpack the archive into. That is a sentence in a proposal, not an action. You unpack it; the agent then probes and records the result.

### The shipped catalogue

The catalogue is a default toolchain, not an encyclopedia. Its value is preference and provenance: which tool to reach for, and where it comes from. Every licence was read from upstream and dated in the entry.

| Domain | Entries |
|---|---|
| Runtimes | `python`, `node` |
| Media | `imagemagick`, `vips`, `oxipng`, `resvg`, `realesrgan`, `ffmpeg`, `exiftool` (CLI); `pillow`, `svgo` (libraries) |
| Documents | `qpdf`, `pandoc`, `typst` (CLI); `reportlab`, `pypdf`, `pdfplumber`, `python-docx`, `openpyxl`, `python-pptx` (libraries) |
| Data | `duckdb`, `jq` (CLI); `pandas`, `matplotlib` (libraries) |

Entries are short and practical: the canonical invocation, the flags that matter, and gotchas already paid for (for example, `ffmpeg` needs `-y` or `-n` or it can hang waiting for an overwrite prompt; `openpyxl` does not evaluate formulas). PyMuPDF and Ghostscript are deliberately absent because they are AGPL-3.0; a project can still add either as a custom entry, knowing the licence.

## Installing and first setup

`mem-toolbox` is listed in the MEM extension manifest, so the agent can propose it when you use `MEM TOOLS` or when a task needs a tool it has no record of. As with any extension, it installs only after you confirm a request naming the files and the source URL, and it is loaded only once it is registered as active in your project's `extensions/EXT.md`.

At installation the agent creates the extension's **bootstrap entry**: your host file, `custom/installed/<host>.md`, holding only the host name, the OS and the answers to two questions. An empty host file is meaningful ("this host is known, nothing probed yet"), and creating it up front means the first path the agent discovers has an obvious home.

1. **Where do portable tools live on this host?** Recorded as `tools root`. The agent must ask rather than guess; it may suggest a directory it has evidence for (one already holding a catalogue tool, or one on `PATH`) and show you that evidence. Valid answers are a directory, `none` (everything comes from installers or a package manager), or a directory that does not exist yet, which is recorded as intended but never created by the agent.
2. **Is `custom/installed/` kept under source control?** The default is yes: "on Windows hosts we use vips at this path" is useful team knowledge. If you answer no, the agent adds an ignore rule for that one folder only, and tells you the cost: the host data then lives in no repository and is lost with the machine.

On a new machine only the first question is asked again; the second belongs to the project. The environment question (dedicated or system) is asked later, the first time a runtime is actually needed on that host.

Because the host file is usually committed, keep it free of personal details: prefer environment-relative paths such as `%LOCALAPPDATA%` or `$HOME`, use a label instead of a hostname if you like, and write per-tool paths relative to the tools root.

## Commands

| Command | What it does |
|---|---|
| `MEM TOOLS` | Read-only. Lists the known tools with their capability, availability on this host, the agent environments, and stale or `outdated` verifications. It does not re-probe anything |
| `MEM TOOLS CHECK` | Probes every runtime entry and every agent environment recorded for this host, writes the results to this host's file only, and reports what is missing or below its minimum version, with a proposal for each. It never installs, never reaches the network, and runs only when you ask, never at session start |

Most of the extension's work happens without a command: the lookup and probing described above run whenever a task needs a tool.

## Configuration

The extension adds no `extensions_<id>_*` options of its own. Its settings are answers recorded in files:

| Setting | Where | Default |
|---|---|---|
| `tools root` | top of the host file | none: asked at installation, never guessed |
| `source control` | top of the host file | `yes` |
| `<runtime> env` (`dedicated <path>` or `system`) | top of the host file | none: asked the first time that runtime is needed; absent means "not asked yet", never `system` |
| `min version` | each catalogue or custom entry | optional; decided offline from upstream support policy, never "latest" |
| Project tool choices | `custom/tools/<tool>.md` and `custom/index.md` | none; they override the catalogue |

The core option `extensions_allow_external_side_effects: true` does **not** waive the install approval described below: that option relaxes confirmation for external actions in general, and a package install executes third-party code.

## Safety and permissions

The extension ships no code, so `extensions_allow_executable_content` does not affect it. Its entries are stored instruction text: reviewed like any other file in your repository, unable to grant themselves permissions your configuration denies, and never carrying a secret. A tool that needs a token documents the variable's name, never its value.

Writes are split by what they represent:

- the host file is written **automatically**, because it records an observation (a version command answered);
- a project tool entry needs **your confirmation**, because "this is what we use for X" is an editorial judgement.

Installing is split by whether the change can be undone by deleting one folder:

| Target | The agent |
|---|---|
| A package into the **dedicated** environment, or creating that environment | may run the install, after your explicit approval |
| A runtime, a CLI tool, or a package into a **system** interpreter (including `npm install -g`) | only proposes the exact command or destination; you run it |

An install approval must name the package, the version or constraint, the environment and the registry, and must say that installing a package runs its code. The package name must come from a catalogue entry's `package` field or be given verbatim by you, because a misspelt package name is not a typo, it is running someone else's code. The agent asks once per package per session, and a refusal is recorded as `declined`.

What it never does:

- install anything on its own initiative, or put an install command inside an entry;
- download, unpack, move or delete anything under your tools root (the one exception is `envs/`, and only with approval), or reorganise your tools directory;
- create a tools root directory that does not exist yet;
- reach the network during `MEM TOOLS CHECK`;
- install a library your **product** depends on into an agent environment. Those belong in your project's own dependency files (`requirements.txt`, `pyproject.toml`, `package.json`) and in `references/`;
- propose again an update you refused, until you ask.

## Where its files and data live

```text
extensions/mem-toolbox/
  index.md                  the specification
  TOOL.template.md          schemas for catalogue and host entries
  catalog/                  the shipped catalogue (base files)
  custom/                   yours: never in the manifest, never touched by updates
    index.md                project capability -> tool
    tools/<tool>.md         project tool entries
    installed/<host>.md     one file per machine (the bootstrap entry)
```

All of this sits inside your knowledge base folder. `custom/tools/` does not exist until the first project entry is written, and that is normal. Updates write only the base files listed in the manifest, so your entries and host data survive every update. Outside the repository, the tools themselves and the dedicated environments live under the tools root you chose.

## Limits and known issues

- **`MEM TOOLS` shows what was last observed.** It does not re-probe; data refreshes when a tool is actually used, or when you run `MEM TOOLS CHECK`.
- **The catalogue is opinionated and small.** Anything outside it goes in a custom entry, which then wins over the catalogue.
- **Licences can go stale.** Each was read from upstream on a recorded date; re-verify before relying on one. For `ffmpeg` the licence of the binary build you installed can differ from the project's, and the `reportlab` entry covers only the open-source toolkit.
- **Some tools reach the network themselves.** For example, a `typst` document that imports a package downloads it at compile time; the agent should say so before compiling.
- **Host data is only as shared as you make it.** If `custom/installed/` is not under source control, it is lost with the machine; that is acceptable only because it can be re-derived by probing.
- **Another machine's record is not proof.** A colleague's host file tells the agent what to try on yours, nothing more.

## See also

- Specification: [src/extensions/mem-toolbox/index.md](https://github.com/Ryadel/MEM/blob/main/src/extensions/mem-toolbox/index.md)
- [Extensions](Extensions)
- [mem-commands](mem-commands), which uses the opposite precedence (base wins)
