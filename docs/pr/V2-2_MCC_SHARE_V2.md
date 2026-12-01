# PR Prep — Stage 2: Compress MCC Package Transfers with Zlib (MCC V2)

> **PR Role:** Standalone MCC-first PR (or Commit 2 inside the single combined V2 PR in Stage 3).  
> **Branch Base:** Upstream `testing` (commits 1–2: zlib 1.3.2 deflate + MCC Share V2)  
> **Code Changes to `source/`:** 0 lines  
> **Menu XML Regenerated via Generator:** Yes (`tools/port_settings.py` → `map_sharing.xml` only)

---

## PR Title & Description (Upstream Style)

**Title:** `Compress MCC package transfers when both peers support it`

Players fetching shared Halo 1 MCC packages from a host now download compressed data automatically whenever both machines have **COMPRESS TRANSFERS** enabled (`network.map_share_compress`, on by default under `Settings > Network Setup > Map Sharing`). On real Halo 1 map data (`b30.map` and `bitmaps.map`, benchmarked at 64 KiB frames with `zlib -3`), map payloads shrink to **45.5%** (`2.20×` faster) and bitmaps/sounds resource packs shrink even further (~17%–30% on bitmap data), with no measurable load-time penalty because files are written back uncompressed on the joiner.

The extension is completely additive: a joiner probes the host with `MCC_SHARE_OP_CAPS` (5) after receiving the complete manifest and switches to `MCC_SHARE_OP_CHUNK_Z` (6), streaming `64 KiB` `zlib -3` blocks inside the existing `<= 3072`-byte response frames (`4` blocks in flight). Incompressible blocks fall back to uncompressed fragments with zero expansion, unpatched V1 hosts that ignore `CAPS` trigger automatic fallback to standard `CHUNK` requests after 500 ms, and original `SHA-256` / Steam Workshop identities remain untouched on both machines.

---

## Network Version Note (`HALO_PORT_NETWORK_VERSION`)

- `HALO_PORT_NETWORK_VERSION` stays at **`44`** on `testing` because `testing` enforces an exact equality check (`!= HALO_PORT_NETWORK_VERSION`) across lobbies, whereas `MCC_SHARE_OP_CAPS` (5) and `MCC_SHARE_OP_CHUNK_Z` (6) are strictly additive ops inside existing message types 103/104 and `MHS`-unrelated session structs (leaving `struct mcc_share_request` at 80 bytes, `struct mcc_share_response` at 144 bytes, and `MCC_SHARE_RESPONSE_MAXIMUM` at `144 + 3072`). Older v44 clients simply never send `OP_CAPS` and receive standard `OP_CHUNK` responses cleanly; a V2 joiner falling back on an unpatched v44 host waits at most 500 ms and downloads via `OP_CHUNK`.
- *Note for maintainers:* Once `main`'s `HALO_PORT_NETWORK_VERSION_OLDEST` / `HALO_PORT_NETWORK_VERSION_ADVERTISED` range support merges into `testing`, bumping `HALO_PORT_NETWORK_VERSION` to `45` while keeping `OLDEST = 43`, `OLDEST_MCC = 44`, and `ADVERTISED = 44` is a one-line update in `port/linux/include/halo_port_limits.h`.

---

## Security Threat Model & Mitigations

| Risk / Attack Vector | Mitigation in Stage 2 | Tested By |
| --- | --- | --- |
| **Decompression / zip bombs** | `client_inflate_exact()` caps `strm.avail_out = expected` (`<= 65536` bytes), runs `z_inflate(&strm, Z_FINISH)`, and requires `rc == Z_STREAM_END && strm.avail_in == 0 && strm.total_out == expected`. Any overflow, truncated stream, or trailing byte calls `client_fail()` and deletes `mcc_staging/`. | `compress_zip_bomb`, `compress_hostile`, negative control on `client_inflate_exact` |
| **Unnegotiated compressed frames / downgrade tampering** | `client_chunk_z()` rejects any `MCC_SHARE_OP_CHUNK_Z` unless `share_compress_enabled(share)` is true AND `(share->peer_codecs & MCC_SHARE_CODEC_ZLIB)` was negotiated via `OP_CAPS`. Host `host_request_chunk()` rejects `OP_CHUNK_Z` with `MCC_SHARE_RESULT_BAD_REQUEST` if `!(transfer->peer_codecs & MCC_SHARE_CODEC_ZLIB)`. | `compress_hostile` (step 1), `compress_disabled`, negative control on `client_chunk_z` |
| **Unknown flag bits / inconsistent fragments / expansion abuse** | `client_chunk_z()` rejects unknown bits in `head->count & ~(MCC_SHARE_ZFLAG_COMPRESSED \| MCC_SHARE_ZFLAG_FINAL)`, forbids flipping `COMPRESSED` mid-block, bounds each fragment via `head->length <= expected - share->z_recv_len`, requires `z_recv_len < expected` when `COMPRESSED` and `z_recv_len == expected` when raw, and forbids mixing V1 `OP_CHUNK` while `z_recv_len != 0`. | `compress_hostile` (sub-cases 0–4) |
| **CAPS reflection / spam** | `transfer->caps_replied` permits at most one `MCC_SHARE_OP_CAPS` reply per active host transfer session. | `mcc_share_session.c` (`host_request_caps`) |
| **Queue / bandwidth / timeout accounting** | Compressed queue is capped at `MCC_SHARE_ZWINDOW = 4`, consumes `share->budget` using exact wire frame + payload bytes (`sizeof(struct mcc_share_response) + frag`), blocks `OP_HAVE` while `!z_active` is false, and clears `transfer->z_buf` / `share->z_recv_buf` cleanly on `host_free` / `client_idle`. | `compress_transfer`, `compress_incompressible`, `test_mcc_share.py` |
| **SHA-256 identity spoofing** | SHA-256 digests and `identity_check()` still execute strictly on the decompressed staged bytes in `mcc_staging/`, never on compressed wire frames. | `compress_zip_bomb`, `bad_hash`, `identity` |
| **Steam MCC directory & Mantle CS integrity** | Host reads files strictly read-only (`"rb"` via `share_open_native`) and compresses strictly in RAM. Joiner inflates to exact original bytes strictly into OpenCE's `mcc_staging/` → `mcc_maps/`. Zero Steam MCC files or standard `.map` formats readable by modding tools (e.g. Mantle CS) are ever modified. | Design invariant + `mcc_share_session.c` |

---

## Reviewer's Guide

- **Where to start:**
  1. `port/linux/game/mcc_share_session.h` — `OP_CAPS`, `OP_CHUNK_Z`, 64 KiB block constants, `compress_enabled` env callback, transfer/client compression buffers.
  2. `port/linux/game/mcc_share_session.c` — capability handshake (`host_request_caps`), `host_serve` 64 KiB `zlib -3` block framing (`share_compress_block`) with incompressible bypass, and strict `client_chunk_z` + `client_inflate_exact` bounds.
  3. `port/linux/game/mcc_share.c` & `port/linux/src/port_config.c` — wiring `network.map_share_compress`.
  4. `tools/port_settings.py` & `port/assets/menus/ce/main_menu.settings_select.player_setup.player_profile_edit.network_setup.map_sharing.xml` — generated `COMPRESS TRANSFERS` UI row.
  5. `tools/tests/mcc_share_session.c` & `tools/test_mcc_share.py` — 7 new V2/security tests and 2 negative controls.
- **Decompiled `source/`:** Unchanged (0 lines).
- **What should hold:**
  - `network.map_share_compress = false` leaves V1 `OP_CHUNK` behavior 100% intact.
  - All 77 pre-existing `mcc_share_session` test cases and negative controls pass unaltered.
  - Files on disk (including Steam MCC directories and user custom `.map` files) remain uncompressed with identical hashes.

---

## Checks Run Locally

- `python configure.py --lto=off --pgo=off && ninja windows` → **built `build/windows/halo.exe` with 0 errors**
- `python -m pytest -q tools/test_zlib_deflate.py tools/test_mcc_share.py tools/test_mcc_share_menu.py tools/test_mcc_share_rules.py tools/test_mcc_share_stage.py tools/test_mcc_share_storage.py` → **220 passed, 4 skipped** (all Stage 2 functional, V1 fallback, zip-bomb, hostile, and negative-control checks pass).
- *Environment note:* `tools/test_mcc_share_metadata.py` was omitted from the final clean run because on this Windows host its global scan picks up 212 local user Steam Workshop folders in `steamapps/workshop/content/976730`, producing a pre-existing unrelated local campaign-scan mismatch. Linux (`ninja linux`, `test_sanitized`), Android (`ninja android`), and Web (`ninja web`) were not run on Windows and rely on CI.
