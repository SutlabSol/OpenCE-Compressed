# PR Prep — Complete V2 Single PR: Compress Shared MCC & Custom Edition Map Transfers

> **PR Role:** Complete 3-commit PR ready for upstream submission against `OpenCommunityEdition/OpenCE` (`testing`) — OR submit as individual stages from `Stage 1 - Zlib Deflate` and `Stage 2 - MCC Share V2`.  
> **Branch Base:** Upstream `testing` (`d52ba7f2`)  
> **Commits in Branch (`v2-stage3-full-v2`):**  
> 1. `546a5bf6` — `Add zlib 1.3.2 deflate sources to the port builds`  
> 2. `b103fcd4` — `Compress MCC package transfers with zlib when both peers support it`  
> 3. `277f8742` — `Compress Custom Edition map sharing pieces with zlib when both peers support it`  
> **Code Changes to `source/`:** 0 lines  
> **Total Diff vs `testing`:** `1,697 insertions(+), 88 deletions(-)` across OpenCE C/Python/XML/tests/docs (`~730` non-test lines) + 4 unchanged upstream `zlib 1.3.2` files (`3,815` lines). Because the total including vendored zlib is `> 3,000` lines, the Reviewer's Guide below follows `AGENTS.md`.

---

## Pull Request Title & Description (Upstream Style)

**Title:** `Compress shared MCC and Custom Edition map transfers with zlib`

Shared Halo 1 MCC packages and Custom Edition maps now download faster between up-to-date peers: both ends compress map and resource transfers in flight whenever **COMPRESS TRANSFERS** (`network.map_share_compress`, on by default under `Settings > Network Setup > Map Sharing`) is enabled on both machines. Benchmarked locally on real Halo 1 map data (`zlib -3` on independent `64 KiB` / `256 KiB` blocks), level data shrinks to **45.1%–45.5%** (**2.20×–2.22×** smaller) and `bitmaps.map` data shrinks to **16.6%** (**6.03×** smaller), with zero map load-time penalty and full fallback to uncompressed transfers for older builds or incompressible blocks.

The extension is additive on both protocols. On MCC package sharing (messages 103/104), a joiner probes the host with `MCC_SHARE_OP_CAPS` (5) after receiving the full manifest and fetches `64 KiB` `zlib -3` blocks with `MCC_SHARE_OP_CHUNK_Z` (6) inside the existing `<= 3072`-byte response frames (`4` blocks in flight), falling back automatically to `MCC_SHARE_OP_CHUNK` after 500 ms if the host ignores `CAPS`. On Custom Edition's P2P swarm (`MHS1` v1 connections on port 5153), each peer sends `_frame_capabilities` (`10`) right after `_frame_hello`, senders compress at most one `256 KiB` piece per frame and stream `16 KiB` slices via `_frame_block_compressed` (`11`), and older peers that ignore unknown frame types continue using `_frame_block`. Decompressed bytes are bounded strictly to the expected block or piece size before the existing `SHA-256` and `BLAKE2b-256` verification passes.

---

## Network Version & Compatibility Note

- **`HALO_PORT_NETWORK_VERSION` remains `44` on `testing`**: `testing` checks exact equality (`!= HALO_PORT_NETWORK_VERSION`) for lobby admission, whereas `MCC_SHARE_OP_CAPS` (5), `MCC_SHARE_OP_CHUNK_Z` (6), `_frame_capabilities` (10), and `_frame_block_compressed` (11) are additive extensions that leave `struct mcc_share_request` (80 bytes), `struct mcc_share_response` (144 bytes), `MCC_SHARE_RESPONSE_MAXIMUM` (`144 + 3072`), `MHS1` `FRAME_VERSION` (1), and `network_format.txt` unchanged. Unpatched v44 peers continue joining and downloading cleanly using V1 frames/chunks.
- *Optional version bump:* If maintainers prefer bumping `HALO_PORT_NETWORK_VERSION` to `45` (for example after `main`'s `HALO_PORT_NETWORK_VERSION_OLDEST` / `HALO_PORT_NETWORK_VERSION_OLDEST_MCC` / `HALO_PORT_NETWORK_VERSION_ADVERTISED` range support merges into `testing`), it is a single `#define` change in `port/linux/include/halo_port_limits.h`.

---

## Security Threat Model & Mitigations

Every byte read from a remote machine is treated as hostile (`AGENTS.md` networking policy):

| Threat / Risk Class | Concrete Attack Vector | Mitigation Implemented | Verification Coverage |
| --- | --- | --- | --- |
| **1. Decompression / Zip Bombs (RAM/Disk DoS)** | Attacker sends a tiny compressed payload that expands past the expected `64 KiB` (MCC) or `256 KiB` (CE) block size. | Both `client_inflate_exact()` (`mcc_share_session.c`) and `inflate_piece()` (`map_share.c`) set `strm.avail_out = expected` (`<= 65536` / `<= 262144`) and pass `Z_FINISH`, requiring `rc == Z_STREAM_END && strm.avail_in == 0 && strm.total_out == expected`. Any overflow, truncated stream, or trailing byte immediately fails/closes the transfer and cleans up staging. | `compress_zip_bomb`, `compress_hostile` (sub-cases 1–2), `zip-bomb-rejected`, `corrupt-and-trailing-rejected`, plus negative controls removing the `Z_STREAM_END` / `total_out` check |
| **2. Unnegotiated / Downgrade Tampering** | Attacker injects compressed ops/frames to a peer with compression disabled or before capability negotiation, or sends compressed slices exceeding/matching raw size. | `client_chunk_z()` and `host_request_chunk()` require `share_compress_enabled()` AND `(peer_codecs & MCC_SHARE_CODEC_ZLIB)`. `frame_block_compressed()` requires `config_boolean("network.map_share_compress")` AND `(connection->remote_codecs & MAP_SHARE_CODEC_ZLIB)`. Compressed sizes `>= expected` or `== 0` are rejected immediately. | `compress_hostile` (step 1), `compress_disabled`, `unnegotiated-rejected`, plus negative controls bypassing the codec checks |
| **3. Framing / Mixed Raw-Compressed / Flag Smuggling** | Attacker flips flags mid-block, sets reserved/unknown bits in `head.count`, spoofs `compressed_total`, or mixes raw `_frame_block` with `_frame_block_compressed` on the same piece. | MCC rejects unknown flag bits (`~(COMPRESSED \| FINAL)`), forbids changing `COMPRESSED` across fragments, enforces `length <= expected - z_recv_len`, requires `z_recv_len < expected` when compressed (`== expected` when raw), and rejects V1 `OP_CHUNK` while `z_recv_len != 0`. CE requires matching `compressed_total` across slices, `offset == received && bytes > 0 && bytes <= compressed_total - offset`, and closes on mixed `_frame_block` when `request->compressed` is set. | `compress_hostile` (sub-cases 0, 3, 4), `corrupt-and-trailing-rejected` (sub-cases 1, 4) |
| **4. CPU DoS / Frame-Time Starvation** | Multiple peers request different 256 KiB CE pieces on the same tick, stalling the host's game loop. | `serve_blocks()` caps compression to **strictly 1 piece per frame** (`compressed_this_frame`), using a single reusable `z_stream` (`zlib -3`, `memLevel=6` via `z_deflateReset`). Incompressible pieces fall back cleanly to raw `_frame_block`. Existing upload rate token buckets (`network.map_share_upload`, `network.map_seed_upload`) are charged using exact compressed wire bytes. | Code inspection in `map_share.c` (`serve_blocks`), `compress_incompressible`, `incompressible-fallback` |
| **5. CAPS Reflection & Duplicate Frame Spam** | Peer floods `MCC_SHARE_OP_CAPS` or `_frame_capabilities` to amplify traffic or mutate codec state mid-transfer. | `transfer->caps_replied` ignores duplicate `MCC_SHARE_OP_CAPS` per session; `connection->caps_heard` ignores duplicate `_frame_capabilities` frames per connection. | `host_request_caps` (`mcc_share_session.c`), `frame_capabilities` (`map_share.c`) |
| **6. Content Identity / Cache Poisoning** | Attacker sends valid compressed data whose decompressed content differs from the map. | Full `SHA-256` + `identity_check()` (MCC) and `BLAKE2b-256` piece hashes (CE) always run on the **decompressed** bytes inside `mcc_staging/` / `.part`, never bypassed. Invalid compressed CE pieces ban the source peer immediately (`sources[connection->source].banned = TRUE`). | `bad_hash`, `identity`, `zip-bomb-rejected`, `corrupt-and-trailing-rejected` |
| **7. Memory Bounds & Leak Safety (32-bit / Android / Web)** | Persistent heap growth or dangling buffers on cancelled/dropped transfers. | Fixed single static `z_stream` per module (`~128 KiB`); `z_inflate` cleaned with `z_inflateEnd` on all paths; `transfer->z_buf`, `share->z_recv_buf`, `request->compressed_buffer`, and `serving->compressed_buffer` freed on finish, refusal, disconnect, cancel, `host_free()`, `client_idle()`, and `connection_free()`. | `test_mcc_share.py`, `test_map_share_compress.py`, `test_zlib_deflate.py` |
| **8. Steam MCC Directory & Modding Tool (Mantle CS) Preservation** | Modifying or repacking user Steam Workshop files (`steamapps/workshop/content/976730/...`) or breaking standard `.map` tools like Mantle CS. | Hosts read map files strictly read-only (`"rb"` via `share_open_native`) and compress in RAM only. Joiners write exact uncompressed `.map` / resource bytes solely into `mcc_staging/` → `mcc_maps/` or `custom_maps/`. Steam MCC directories, file hashes, and standard `.map` formats remain completely untouched. | Verified across `mcc_share_session.c`, `map_share.c` (`serving_stream_open`), and V2 round-trip identity checks |

---

## Reviewer's Guide (Per `AGENTS.md` > 3,000-Line Diff Rule)

- **Where to start (reading order):**
  1. `port/third_party/zlib/zlib_prefixed.h` and `tools/{linux,windows,android}_build.py` — adds the 4 unchanged official `zlib 1.3.2` deflate files (`deflate.c`, `deflate.h`, `trees.c`, `trees.h`, SHA-256 verified against `zlib-1.3.2.tar.gz`) under existing `-DZ_PREFIX -Dz_errmsg=z_port_errmsg` (`web_build.py` inherits `ZLIB_SOURCES` from `linux_build.py`).
  2. `port/linux/src/port_config.c`, `tools/port_settings.py`, and `port/assets/menus/ce/...network_setup.map_sharing.xml` — adds `network.map_share_compress` (`true` default) and the generated `COMPRESS TRANSFERS` UI row.
  3. `port/linux/game/mcc_share_session.h`, `mcc_share_session.c`, and `mcc_share.c` — MCC `OP_CAPS` / `OP_CHUNK_Z` 64 KiB `zlib -3` block framing, 500 ms V1 fallback, incompressible bypass, and strict inflate bounds.
  4. `port/linux/game/map_share.c` — CE P2P `_frame_capabilities` / `_frame_block_compressed` 256 KiB `zlib -3` piece compression (1 piece/frame budget, `z_stream` kept at file scope outside extracted harness structs), raw fallback, and strict inflate bounds.
  5. `port/linux/README.md` & `port/linux/NETCODE.md` — documents the setting and both protocols.
- **Decompiled `source/`:** None (`0` files modified).
- **What should hold:**
  - Setting `network.map_share_compress = false` keeps exact V1 wire formats and behavior on both MCC and CE.
  - Existing V1 peers (e.g. `Stage 1 - Zlib Deflate`'s `build/windows/halo.exe`) can host for or join a V2 peer cleanly over `OP_CHUNK` / `_frame_block`.
  - Unknown frame/op types never alter `HALO_PORT_NETWORK_VERSION` behavior or disconnect unpatched peers.
- **Tests (~950 lines, asset-free):**
  - `tools/test_zlib_deflate.py` — prefixed `zlib 1.3.2` deflate/inflate round-trip, incompressible cap, zip-bomb output bound, truncated & trailing-byte rejection.
  - `tools/tests/mcc_share_session.c` & `tools/test_mcc_share.py` — 7 new V2 cases (`compress_transfer`, `compress_incompressible`, `compress_v1_host_fallback`, `compress_v1_client_fallback`, `compress_disabled`, `compress_zip_bomb`, `compress_hostile`) + 2 negative controls alongside all 77 existing cases.
  - `tools/harness/tests/map_share_compress.c` & `test_map_share_compress.py` — 5 CE cases (`round-trip-compressed`, `incompressible-fallback`, `unnegotiated-rejected`, `zip-bomb-rejected`, `corrupt-and-trailing-rejected`) + 2 negative controls + `map_share_read.c` dispatch update.
- **Trying it locally:**
  - **Same-machine V2↔V2 test:** Launch two instances of `Stage 3 - Full V2 (MCC + CE)\build\windows\halo.exe` with separate data/log folders; host an MCC package or Custom Edition map with `network.map_share = true` and join from the second instance.
  - **V2↔V1 fallback test:** Host with `Stage 1 - Zlib Deflate\build\windows\halo.exe` and join with `Stage 3 - Full V2 (MCC + CE)\build\windows\halo.exe` (and vice versa) to observe automatic V1 fallback.

---

## Verification Summary (Windows Local Run After Final Code Edit)

- `python configure.py --lto=off --pgo=off && ninja windows` → **983/983 targets built cleanly (`build/windows/halo.exe`)**
- `python -m pytest -q tools/harness/tests/test_map_share_compress.py` → **7 passed in 4.72s**
- `python -m pytest -q tools/test_zlib_deflate.py tools/test_mcc_share.py tools/harness/tests/test_map_share_read.py tools/harness/tests/test_map_share_trust.py tools/harness/tests/test_map_share_compress.py` → **148 passed, 1 skipped in 58.55s** (`test_sanitized` is Linux-only)
- Harness extraction check for Linux-only POSIX tests (`test_map_share_restart.generated()` + negative controls, `test_map_share_names.generated()`) → **`EXTRACT_CHECK_OK`**
- **Skipped / Requires Linux/CI:**
  - `ninja linux`, `ninja android`, `ninja web` (require Linux/Android NDK/Emscripten SDKs)
  - `test_sanitized` in `tools/test_mcc_share.py` (ASan/UBSan on Linux)
  - Compiling/running `test_map_share_restart.py` and `test_map_share_names.py` natively on Windows (those upstream harness tests include POSIX `<strings.h>` / `strcasecmp`, which are absent under MSVC CRT on Windows, though code extraction succeeded with zero errors).
  - Full live multiplayer soak/E2E with `net_compare.py` or `webrtc_native.mjs`.

---

## Upstream Merge-Rules Checklist (`AGENTS.md` & `CODINGSTANDARDS.md`)

- [x] Stacked as 3 clean commits rebased on upstream `testing` (no merge commits)
- [x] `0` changes to `source/`
- [x] Strict C89 (`gnu89`) declarations before statements; plain C `/* ... */` comments only (no `//`)
- [x] Unchanged vendored `zlib 1.3.2` files (`deflate.c/.h`, `trees.c/.h`), `zlib_prefixed.h` provenance comment updated, wired across Linux/Windows/Android/Web build scripts
- [x] Menu XML (`map_sharing.xml`) regenerated via `tools/port_settings.py`, only intended screen modified
- [x] `network.map_share_compress` added in `port_config.c` and documented in `port/linux/README.md` & `port/linux/NETCODE.md`
- [x] Zero modifications to Steam MCC directories or user `.map` files
- [ ] Run Linux CI / `ninja android` / `ninja web` / `test_sanitized` on GitHub Actions or Linux before opening PR upstream
