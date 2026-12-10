# Third-Party Notices

This file records the third-party binaries bundled with Super Downloads and what was verified about the build and license of each one.

From version 1.5.11, the app includes this file and the license texts for FFmpeg and the libraries linked into its Apple Silicon build, in `Super Downloads.app/Contents/Resources/licenses/`.

This document is a **factual record of current posture**, not a legal opinion. Where evidence was incomplete, that is stated explicitly rather than assumed.

---

## FFmpeg

**What it is:** A multimedia framework used by the app to transcode downloaded video into Premiere Pro–compatible H.264/AAC/MP4.
Upstream project: https://ffmpeg.org/

**Verified build identity — the two architecture variants are NOT the same build:**

| Arch | Version | Origin string | Config highlights (from `-version` / `-L`) |
|---|---|---|---|
| `aarch64-apple-darwin` | 7.1.5 | rebuilt 2026-10-27 from the official FFmpeg tarball ([`scripts/build-ffmpeg-arm64.sh`](scripts/build-ffmpeg-arm64.sh); Apple clang 21) | `--enable-gpl --enable-version3 --enable-libx264 --enable-libmp3lame --enable-libdav1d --enable-videotoolbox --enable-audiotoolbox` (static, arm64, min macOS 12.0; **no** `--enable-nonfree`) |
| `x86_64-apple-darwin` | 6.1.1-tessus | `https://evermeet.cx/ffmpeg/` (Apple clang 11.0.0) | `--enable-gpl --enable-version3` — **no** `--enable-nonfree` |

**License identity as verified — divergent per architecture:**

- **aarch64 build:** rebuilt 2026-10-27 as FFmpeg 7.1.5 (official tarball from ffmpeg.org, GPG signature verified) with `--enable-gpl --enable-version3` and **without** `--enable-nonfree`. `ffmpeg-aarch64-apple-darwin -L` prints the GPL v3-or-later text and no nonfree warning. Statically linked components: x264 (stable branch, commit b35605ac, GPLv2+), LAME 3.100 (LGPL), dav1d 1.5.4 (BSD-2-Clause); Apple VideoToolbox/AudioToolbox are system frameworks. Effective license: **GPL v3 or later**. This replaces the earlier 6.0 build that was compiled with `--enable-nonfree`.
  **Corresponding source (GPL):** the exact source tarballs used for this build (FFmpeg 7.1.5, x264, LAME 3.100, dav1d 1.5.4) and its build configuration are attached to each release that offers the app for download (1.5.10 and later) as `ffmpeg-arm64-source-*`, and are also available on request from support@superdownloads.app.
- **x86_64 build:** compiled with `--enable-gpl` and `--enable-version3`, without `--enable-nonfree`. `-L` output prints GPL v3 license text (no nonfree warning). Effective license for this build: **GPL v3 or later**.
  **Corresponding source (GPL):** the FFmpeg release tarball matching this binary's version (read from the binary at release time, currently 6.1.1) and its build configuration (the `-version` output) are attached to each release that offers the app for download (1.5.10 and later) as `ffmpeg-x86_64-source-*`. For the third-party libraries linked into this upstream build, source is available on request from support@superdownloads.app (and from the build's origin, https://evermeet.cx/ffmpeg/).

**How this was checked:** on 2026-11-30, by running `-version` and `-L` on the ffmpeg and ffprobe inside both 1.5.10 downloads (Apple Silicon and Intel).

**Canonical upstream pointers (no license text pasted here):**
- https://www.ffmpeg.org/legal.html
- https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html (baseline FFmpeg license without `--enable-gpl`/`--enable-version3` — not the mode either vendored build uses)
- https://www.gnu.org/licenses/gpl-3.0.html (applies to both builds, per `--enable-version3` and its own `-L` output)

## FFprobe

**What it is:** FFmpeg's companion media-inspection tool, used to read metadata/duration/codec info from downloaded video. Ships from the same FFmpeg project and source tree as the ffmpeg binaries above.
Upstream project: https://ffmpeg.org/ffprobe.html

**Verified build identity:** identical lineage split to ffmpeg above — confirmed by running `-version` on both archs.

| Arch | Version | Origin string | Config highlights |
|---|---|---|---|
| `aarch64-apple-darwin` | 7.1.5 | rebuilt 2026-10-27 (same build as ffmpeg above) | `--enable-gpl --enable-version3 --enable-libx264 --enable-libmp3lame --enable-libdav1d --enable-videotoolbox --enable-audiotoolbox` (static, arm64, min macOS 12.0; **no** `--enable-nonfree`) |
| `x86_64-apple-darwin` | 6.1.1-tessus | `https://evermeet.cx/ffmpeg/` (Apple clang 11.0.0) | `--enable-gpl --enable-version3`, no `--enable-nonfree` |

**License identity as verified:** the aarch64 `ffprobe` is the same 7.1.5 GPL build as ffmpeg above (rebuilt 2026-10-27, no `--enable-nonfree`); its `-L` prints GPL v3-or-later text. The x86_64 `ffprobe -L` also prints GPL v3 text, no nonfree warning (GPL v3 or later). Corresponding source for both builds (aarch64: FFmpeg 7.1.5, x264, LAME 3.100, dav1d 1.5.4; x86_64: the matching FFmpeg release tarball) and each build configuration are attached to each release that offers the app for download (1.5.10 and later) (`ffmpeg-arm64-source-*`, `ffmpeg-x86_64-source-*`), and are also available on request from support@superdownloads.app.

**Canonical upstream pointers:** same as FFmpeg above (ffprobe ships under the same license terms as the ffmpeg binary from the same build).

## yt-dlp

**What it is:** A command-line media downloader/extractor; the core engine behind the app's download functionality.
Upstream project: https://github.com/yt-dlp/yt-dlp

**Verified build identity:** both 1.5.11 downloads contain the same universal build (Apple Silicon and Intel) of yt-dlp `2026.12.06` (checked with `--version` on 2026-12-10). The app then updates yt-dlp by itself, so an installed copy can be newer.

**License identity:** yt-dlp itself is under **The Unlicense**. The app includes its standalone macOS build, which also contains other software under other licenses. Examples: Python (PSF-2.0), OpenSSL 3 (Apache-2.0), curl-impersonate and curl_cffi (MIT), PyCryptodome (public domain and BSD-2-Clause), certifi (MPL-2.0) and **mutagen (GPL-2.0-or-later)**.

The yt-dlp project's full list, with every license text, is inside the app: `Super Downloads.app/Contents/Resources/yt-dlp-engine/_internal/THIRD_PARTY_LICENSES.txt`. That list covers its builds for every system, so some entries are not in the Mac build. For example, GNU Readline is listed, but the Mac build uses the libedit that comes with macOS. According to the yt-dlp project, the source code of these components is available from the original projects, or from maintainers@yt-dlp.org if it cannot be obtained there.

**Canonical upstream pointer:** https://github.com/yt-dlp/yt-dlp/blob/master/LICENSE
