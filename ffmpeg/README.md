# FFmpeg source snapshot and provenance

This directory contains an unmodified source snapshot of the FFmpeg core revision identified by
the ready-made Windows build currently selected for Sequora Forge. It contains only the uncompiled
upstream source distribution: code, build definitions, documentation, licenses, and upstream test
fixtures. It does not contain `ffmpeg.exe`, `ffprobe.exe`, DLLs, static libraries, installers,
object files, or any binary produced by a compiler.

## Snapshot identity

- Upstream project: [FFmpeg](https://ffmpeg.org/)
- Upstream repository: [FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg)
- Full commit: [`9047fa1b084f76b1b4d065af2d743df1b40dfb56`](https://github.com/FFmpeg/FFmpeg/commit/9047fa1b084f76b1b4d065af2d743df1b40dfb56)
- Git tree: `b6e52ac6fc8cf5f12ee90e5385566824829ad113`
- Gyan build identification: `ffmpeg version 8.1-full_build-www.gyan.dev`
- Gyan release: [ffmpeg 8.1 builds](https://github.com/GyanD/codexffmpeg/releases/tag/8.1)
- Upstream archive URL used for this import:
  `https://github.com/FFmpeg/FFmpeg/archive/9047fa1b084f76b1b4d065af2d743df1b40dfb56.zip`
- Downloaded archive SHA-256:
  `422B7239139428EA17C20D2220EBB6B029CC4C727B4BC465C6A6F9A34B18AA71`

The extracted upstream files are in [`source/`](source/). The original FFmpeg GPL and LGPL license
texts, build system, documentation, and copyright notices are preserved inside that directory.
Sequora did not author this code and does not claim ownership of it.

## Binary-exclusion audit

The imported tree was audited on 2026-08-13 before commit:

- files: `10,131`;
- aggregate file bytes: `88,124,228`;
- files larger than 50 MiB: `0`;
- PE/Windows `MZ` signatures: `0`;
- `.exe`, `.dll`, `.com`, `.msi`, `.msp`, `.sys`, `.pdb`, `.lib`, `.a`, `.so`, `.dylib`, `.o`,
  `.obj`, `.class`, or `.jar` files: `0`.

## Coverage limitation for the Gyan full build

This snapshot covers the FFmpeg core at the exact revision linked by Gyan for its 8.1 release. It
does **not**, by itself, constitute the complete corresponding source for Gyan's static
`release-full` binary.

That binary incorporates many external libraries, including GPL-covered x264 and x265. Their
versions are recorded in [`../licenses/FFMPEG-GYAN-README.txt`](../licenses/FFMPEG-GYAN-README.txt),
but their exact source trees, any downstream patches, and the exact scripts used by Gyan to produce
the binary are not supplied by the Gyan mirror. The mirror contains release binaries and points to
the FFmpeg core commit; its Git repository does not publish the build recipe.

Consequently:

- this directory is a verified FFmpeg core source mirror and attribution resource;
- it must not be described as a complete source bundle for the selected Gyan full build;
- its presence does not clear the project's public-binary redistribution gate;
- Sequora Forge 1.0.0 must not publish the current Gyan-based binary unless the remaining exact
  covered sources and build material are obtained and reviewed, or the binary is replaced by a
  reproducible build whose complete source inputs are available.

This repository records technical provenance and a conservative compliance policy. It is not a
substitute for legal advice.
