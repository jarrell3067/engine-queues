# REPORT — NEXT_BRIEF item 50: the board icon

Written by Code, 2026-11-15 PST. Times and pids come from `date`, file mtimes, `ps` and `launchctl list`.

## What changed (display only; nothing fingerprinted)

`brand/dipper_logo_2026-11-15.png` is now the favicon and the home-screen icon on:
- the desk board (8787);
- the phone route (8788), served by the same process since item 48;
- the public build.

| file | sha256[:12] | change |
|---|---|---|
| dipper/brandicon.py | 06f2e1aaff9a | **new**; the one home for the icon files and the head tags |
| dipper/assets/icon/apple-touch-icon.png | 0110949de0c1 | **new**; 180×180 opaque RGB, 31,446 B |
| dipper/assets/icon/favicon-32x32.png | c906a2808301 | **new**; 32×32, 1,670 B |
| dipper/assets/icon/favicon.ico | e80aeef0fad5 | **new**; 16, 32 and 48 px, 5,404 B |
| dipper/serve.py | 5700001ca871 → b25d5af8c193 | GET allowlist route for the four icon URLs (ETag/304); no path join |
| dipper/ledger.py | 43900431e70e → 71603ddf39bf | head tags on the desk (absolute hrefs) and the public page (relative hrefs); the public build copies the 3 files beside index.html (write_if_changed) |

- **The icons are generated from the brand PNG.** `python -m dipper.brandicon` regenerates them: Pillow LANCZOS, every size taken straight from the full image. A non-square source is refused.
- **The home-screen label is "Dipper"** (`apple-mobile-web-app-title`). Without it iOS would show a truncated "Dipper status".
- **iOS's automatic `/apple-touch-icon-precomposed.png` request** is answered with the same 180 px file.
- **The diffs** are in scratchpad/item50/out/{serve,ledger}.diff. **The originals** are in scratchpad/item50/pre_swap/.

## Tests: tests/test_item50_board_icon.py (new)

The named delta is +1 test file, so the suite goes from 177 to **178** files.

**What it checks:**

| test | checks |
|---|---|
| T1 | file sizes and modes; a byte-identical regeneration from the brand PNG (a missing PNG is a FAIL) |
| T2 | the head-tag contents |
| T3 | the public build: tags in `<head>`; the 3 files byte-identical; a second build rewrites nothing |
| T4 | the desk head |
| T5 | a real serve.run_server on both listeners (described below) |

T5 against the real server, on both listeners:
- each of the 4 routes returns 200 with the right type and bytes;
- an If-None-Match request gets 304;
- 5 off-allowlist paths get 404;
- the phone POST gets 409;
- 0 build spawns.

**Results:**

| run | result |
|---|---|
| shadow, 12:58–13:00 | **55/55 PASS** |
| control, pre-item-50 code | **FAIL** (no brandicon) |
| control, module only | **FAIL** (T3) |
| control, desk tag removed + old serve | **FAIL** (19 failures: T4 + T5) |
| live, after the swap (14:23:31 → 14:27:12) | **55/55 PASS** (scratchpad/item50/out/test_live.log) |
| full sequential suite, 14:29:36–15:29:14 (scratchpad/suite/2026-11-15item50) | **178 files, 178 passed, 0 failed**; all dipper/ files CLEAN |

**What the suite's "results/ touched" list means.** It is `git diff HEAD -- results`. Every entry was already uncommitted before the run except `results/shared_ephemerides.json`. A test rebuilt that derived cache at 15:23:07: n_records 7218 → 7219, n_stars 3186 → 3187. The extra star is v30's uncommitted `kic10063820.json`. This is expected cache behaviour; it is not caused by item 50.

**Gate:** PASSED 3ce6607f2da3, 0 differences over 192 (checked 15:29:37). Nothing fingerprinted was touched.

## Deploy and live checks

- **Survey loop:** stopped by Matt (launchctl stop) at **14:22:44**, pid 64408, SIGTERM stop event. No survey process was running.
- **STOP_SURVEY:** touched at **14:23:15**.
- **Machine lock:** held by Beacon since 14:23:04 (item 105 RS1 radio measurement).
- **Swap:** at **14:23:31**.
- **com.dipper.serve:** `launchctl stop` at 15:29:47 (pid 37689 exited) and `launchctl start` at 15:29:53. New pid **7405**, answering by 15:29:59.

**Results:**
- **8787 and 8788.** All 4 icon routes return 200. Each body hashes to the file above, with image/x-icon or image/png. A POST to 8788 gets 409, and a POST to 8787 gets 404.
- **The served desk page** (`GET /` on 8787 and 8788) carries the 3 link tags and the title meta in its head.
- **results/status.html** was built at 15:23:31 with the new code and carries the tags.
- **The public build.** results/public/index.html was built at 15:23:32 with the relative tags. favicon.ico, favicon-32x32.png and apple-touch-icon.png sit beside it, byte-identical to dipper/assets/icon/.

**Note.** results/public/ now holds 3 small images beside index.html. tests/test_public_disclosure.py checks only index.html, and the images contain no target data. Whoever deploys dipperengine.com should upload the 3 files along with index.html; I found no deploy script in the repo.

## Not done / for Matt

- **Phone check (Matt).** Open the phone route in Safari, then Share → Add to Home Screen. The tile should show the new logo, labelled "Dipper". Code can only verify that 8788 serves the files. If an old icon appears, remove the old home-screen tile first: iOS caches it.
- **The loop has NOT been resumed.** Per Matt's instruction (received after the 14:22:44 stop), STOP_SURVEY stays in place until MAST answers normally twice in a row; see CODE_STATUS for the probe log. v30's 24 error-retryable stars will not be re-run until then.
