# TC Toolkit library stub packs

Compile-only stub libraries for unit tests in [TC Toolkit](https://github.com/AbuShaqra/tc-toolkit), the VS Code
extension for Beckhoff TwinCAT 3 PLC projects.

These packs are for **TwinCAT 3** (`index.json` says `"platform": "twincat3"`).

A unit test of PLC code that calls a vendor library block (`MC_Power`, `AXIS_REF`, `TON` …) does not compile on a
PC without that library's declarations. Each pack here is one compiled `.stlib` per library: its types, function
blocks, functions and interfaces, with empty bodies. Blocks do nothing and outputs keep their initial values, so a
test can call the code under test and check its own logic.

## Using them

You don't download anything by hand. TC Toolkit reads the libraries your `.plcproj` references, downloads the
matching packs from the latest release here, checks each one against its SHA-256 and caches it in
`~/.tc-toolkit/library-stubs`. It then passes the packs to the compiler for unit test runs. The **PLC Libraries**
view also shows a pack's definitions for a library your machine has no local data for.

- `tcToolkit.tests.libraryStubs`: `download` (default) or `off`.
- `tcToolkit.tests.libraryStubsFolder`: a folder of your own `.stlib` files to use instead.

## For AI agents

TC Toolkit's MCP server has a set of library tools that read these same packs, so a coding agent such as Claude Code
or Copilot can look up vendor libraries while it writes PLC code. They work offline once a pack is cached and are
free.

- `list_libraries`: the libraries, filtered by category or keyword, each with a one-line description and its
  dependencies.
- `find_library_symbol`: which library declares a block, type, interface or global, and in which folder (DUT,
  GVL, ITF or POU).
- `get_library`: a library's description and its contents grouped by folder.
- `get_library_symbol`: one symbol's full declaration, with its inputs, outputs, types and defaults, and a link to
  the vendor's public documentation.
- `suggest_libraries`: libraries ranked for a task such as "read a drive parameter over SoE", each marked as
  already referenced by your `.plcproj` or still to be added in XAE's Library Manager.

Every answer says it comes from a stub: the declaration only, with no behaviour. The descriptions and one-line
summaries are written in our own words. For a pack, they come in its `<Library>.docs.json`, published next to its
`.stlib`.

## What a release holds

| File | What it is |
| --- | --- |
| `index.json` | The pack index (format 1): `packVersion`, and for each library its `file`, `sha256`, the other packs it depends on, the `.stlib` format, its category, and its docs file |
| `<Library>.stlib` | The compiled stub library |
| `<Library>.pack.json` | The pack's vendor record |
| `<Library>.docs.json` | The library's description and, for each symbol the pack declares (a block, type, interface, global, method or property), its folder, kind, one-line summary, exact declaration and public documentation link, for the MCP library tools |
| `NOTICE.md` | The notice below |

Releases are built and published by CI. This repository holds no source.

## Limits

- An input or output whose type a pack does not have is left out. A test that sets it fails to compile with a clear
  error rather than running wrongly.
- *Compile Project* in TC Toolkit does not use the packs. It keeps the exact declarations from the libraries
  installed on your machine.

## Notice

These packs are made by Albara Abu Shaqra. They are **not affiliated with or endorsed by Beckhoff Automation**. TwinCAT
is a trademark of Beckhoff Automation GmbH & Co. KG.

The names, types, parameters and default values in them match the vendor's libraries, so that code written against
those libraries compiles. They come from the vendor's public online documentation and, since version 0.5.0, also
from declarations read from installed copies of the libraries. The packs hold declarations only: every function
block, function and method has an empty body.

The packs are **for unit tests on a PC only**. They do not control hardware and must never be used on a real
controller or machine.
