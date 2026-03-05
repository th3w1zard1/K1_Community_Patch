# AGENTS.md

## Project overview

KOTOR 1 Community Patch (K1CP) — a community-maintained game modification for Star Wars: Knights of the Old Republic (2003). This is **not** a traditional software project; it is a game mod consisting of NWScript source files and pre-built binary game assets.

### Repository structure

- `Source/` — 824 NWScript (`.nss`) source files (game scripts)
- `tslpatchdata/` — Installer payload: compiled scripts (`.ncs`), 3D models (`.mdl`/`.mdx`), textures (`.tpc`/`.tga`), dialogs (`.dlg`), templates (`.utc`/`.utp`/`.utd`), modules (`.mod`), 2DA tables (`.2da`), TLK string tables (`.tlk`), and the TSLPatcher configuration (`changes.ini`)

### Key files

- `changes.ini` — TSLPatcher/HoloPatcher installer configuration (~26K lines)
- `.editorconfig` — Tab indentation (size 4) for `.nss` files

## Cursor Cloud specific instructions

### Development tools

The `pykotor` and `holopatcher` Python packages are installed and provide the KOTOR modding toolkit. Key commands (all via `pykotorcli` in `~/.local/bin`):

| Command | Purpose |
|---|---|
| `pykotorcli assemble <file.nss> -o <file.ncs> -I Source/` | Compile NWScript source to bytecode |
| `pykotorcli decompile <file.ncs>` | Decompile NCS bytecode back to NSS |
| `pykotorcli disassemble <file.ncs>` | Disassemble NCS to readable text |
| `pykotorcli validate <file>` | Validate game asset format (2DA, GFF/UTC/DLG, etc.) |
| `pykotorcli diff <path1> <path2>` | Compare game files |
| `holopatcher --validate --tslpatchdata tslpatchdata --game-dir <path>` | Validate mod installer config (requires game dir) |

### Compiling NWScript files

Always pass `-I Source/` so the compiler can resolve `#include` directives that reference other `.nss` files in the `Source/` directory. Example:

```
pykotorcli assemble Source/cp_act_atkmelend.nss -o /tmp/cp_act_atkmelend.ncs -I Source/
```

Files named `cp_inc_*.nss` and `k_inc_*.nss` are include-only files (no `main()` entry point); they will fail to compile standalone — this is expected.

### Known pykotor compiler limitations

- ~37 of 824 scripts fail to compile due to pykotor-specific issues (include files without entry points, `AutoDC` redefinition conflicts, minor syntax edge cases). These are **not** bugs in the repository; the scripts compile correctly with the original `nwnnsscomp` KOTOR compiler.
- The `PATH` must include `~/.local/bin` for `pykotorcli` and `holopatcher` to be found.

### No traditional build/lint/test/run

This project has no package manager, build system, test framework, CI pipeline, or runnable application. The "build" is compiling `.nss` to `.ncs`; the "test" is installing the mod into a KOTOR game installation and verifying fixes in-game. Full mod installation validation with HoloPatcher requires a KOTOR game directory.
