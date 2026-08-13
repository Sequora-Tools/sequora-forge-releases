# Third-party notices

Sequora Forge contains or interacts with third-party software. Copyright and license rights remain
with their respective owners.

## FFmpeg and FFprobe

- Copyright: the FFmpeg developers and respective contributors.
- Project: https://ffmpeg.org/
- Ready-made Windows build distributor: Gyan Doshi / https://www.gyan.dev/ffmpeg/builds/
- Build identification: `8.1-full_build-www.gyan.dev`
- Source revision reported with the build:
  https://github.com/FFmpeg/FFmpeg/commit/9047fa1b08
- License reported with this static full build: GNU GPL version 3 or later.

The unmodified license text and distributor build README are in [licenses](licenses/). The exact
FFmpeg core revision identified by the distributor is mirrored, without compiled binaries, under
[`ffmpeg/source`](ffmpeg/source); its provenance and audit are documented in
[`ffmpeg/README.md`](ffmpeg/README.md).

That core snapshot is only part of the source coverage for the selected static full build. Every
release containing the binaries must also provide the exact covered external-library sources and
applicable build material. The current public mirror does not yet satisfy that complete-source
gate and must not be used to claim otherwise.

FFmpeg is a trademark of Fabrice Bellard, originator of the FFmpeg project. Sequora Forge is not
affiliated with or endorsed by the FFmpeg project or gyan.dev.

## Other components

The complete installer also includes software under its own terms, including Python, Tauri and
Rust crates, React, React DOM, Lucide React, Vite, TypeScript, and installer material produced with
NSIS. The installer carries the notices and license files selected during the reproducible
packaging process.

Third-party license terms prevail over any inconsistent summary in this document.
