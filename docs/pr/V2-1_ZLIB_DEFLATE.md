# PR Prep — Stage 1: Add zlib 1.3.2 Deflate to Port Builds

> **PR Role:** Commit 1 / Foundation inside the V2 PR (or standalone prep commit).  
> **Branch Base:** Upstream `testing`  
> **Code Changes to `source/`:** 0 lines  
> **Local Binary Role:** Stock-protocol V1 baseline (`build/windows/halo.exe`) for side-by-side fallback testing against Stages 2 & 3.

---

## PR Title & Description (Upstream Style)

**Title:** `Add zlib 1.3.2 deflate compression to the port builds`

OpenCE already vendors zlib 1.3.2 (`inflate` only) across Linux, Windows, Android, and Web with all symbols prefixed `z_` so it never collides with the game's original 1998 zlib 1.1.3 in `source/memory/zlib`. This commit adds the four unchanged upstream `deflate` files from the same zlib 1.3.2 release and builds them across all four platforms, with an asset-free regression test covering round-trips, incompressible inputs, zip-bomb output bounds, and truncated/corrupt streams.

Nothing in network gameplay, menus, or on-disk map formats changes in this commit alone.

---

## Upstream Provenance & SHA-256 Checksums

All files were copied **unchanged** from official `zlib-1.3.2.tar.gz` (`https://github.com/madler/zlib/releases/download/v1.3.2/zlib-1.3.2.tar.gz`). Existing repo files `inflate.c` and `zlib.h` were verified byte-for-byte identical (LF-normalized) against the archive before copying.

| File | LF SHA-256 | Licence |
| --- | --- | --- |
| `port/third_party/zlib/deflate.c` | `ea9ca4eb51b1a71aaf214b99f4a9fab177253d6268cae8e4c26d44d1812e52c2` | zlib |
| `port/third_party/zlib/deflate.h` | `21f4ea0973dab272fb26e93305ccf8628c8dc07e6c5df09a9861825b1920ba5d` | zlib |
| `port/third_party/zlib/trees.c` | `a16217d5ea6d8342ff08afe5207b1dab620f05610e121dda55b4f9aae9de4f68` | zlib |
| `port/third_party/zlib/trees.h` | `bb0a9d3ca88ee00c81adb7c636e73b97085f6ef1b52d6d58edbe2b6dc3adeb4d` | zlib |

---

## Security Risks Addressed

| Threat / Risk | How Addressed |
| --- | --- |
| **Symbol collision with `source/memory/zlib` (1.1.3)** | Compiled with existing `-DZ_PREFIX -Dz_errmsg=z_port_errmsg` (`zlib_prefixed.h`), giving every encoder/decoder symbol a `z_` prefix. Verified clean Windows link alongside `source/memory/zlib/`. |
| **Unbounded memory allocation on 32-bit / Android / Web** | Regression test verifies `z_deflateInit2` at `memLevel=6` (`~128 KiB` state) and `z_deflateReset` reuse with zero per-block churn. |
| **Decompression bomb / trailing garbage / truncation** | `tools/test_zlib_deflate.py` enforces strict `avail_out = expected_len`, `Z_STREAM_END`, `avail_in == 0`, and `total_out == expected_len`. |
| **Steam MCC directory / Mantle CS file safety** | No file I/O, map formats, or sharing protocols are modified; Steam MCC files and Mantle CS `.map` files remain untouched. |

---

## Checks Run Locally

- `python -m pytest -q tools/test_zlib_deflate.py tools/test_mcc_share.py` → **103 passed, 1 skipped** (`test_sanitized` Linux-only)
- `python configure.py --lto=off --pgo=off && ninja windows` → **983/983 targets built cleanly (`build/windows/halo.exe`)**
- Not run locally (require Linux/Android/Web SDK toolchains in CI): `ninja linux`, `ninja android`, `ninja web`.

---

## OpenCE Merge-Rules Checklist

- [x] Branched cleanly off upstream `testing` (no merge commits)
- [x] `0` changes in `source/`
- [x] Unchanged vendored third-party files with `zlib` license & `zlib_prefixed.h` provenance note updated
- [x] Wired across all 4 build scripts (`tools/linux_build.py`, `tools/windows_build.py`, `tools/android_build.py`, and inherited by `tools/web_build.py`)
- [x] Asset-free test included (`tools/test_zlib_deflate.py`)
