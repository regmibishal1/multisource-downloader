Dependencies
============

Three files say which versions the app uses:

- `pyproject.toml`: the lowest versions the app works with, for `pip install .` (with extras: `instagram`, `drive`, `webview`, `images`, `all`).
- `requirements.txt`: the exact versions of what the app needs at run time, installed into `penv`.
- `requirements-lock.txt`: a snapshot of every package (run time, build and test tools) the test suite last passed with, plus the Python, ffmpeg and Deno versions.

`tests/test_dependencies.py` checks that the three agree.

Updating a dependency
---------------------

1. Save the current state: `.\penv\Scripts\python.exe -m pip freeze > penv-before.txt` (keep it outside the repository).
2. Install the new version: `.\penv\Scripts\python.exe -m pip install "<package>==<version>"`.
3. Update its pin in `requirements.txt` (and the lower bound in `pyproject.toml` if the app now needs the newer version).
4. Run the tests: `.\penv\Scripts\python.exe -m unittest discover -s tests -p "test_*.py"`.
5. Take a new snapshot: `.\penv\Scripts\python.exe scripts/snapshot_env.py`.
6. Add a line to the log below.
7. Before pushing: `python scripts/check_public.py --commits origin/master..HEAD`.

Dependabot (`.github/dependabot.yml`) opens a monthly pull request when a newer version exists for
`pyproject.toml` or the CI workflow's actions. It does not touch `requirements.txt` or
`requirements-lock.txt`, so treat its pull request as a reminder: follow the steps above for that
package in `penv`, push the result to the Dependabot branch (or a new one), and close the Dependabot
pull request if it is replaced. Security alerts and security updates are on separately.

To go back, reinstall from the saved freeze: `.\penv\Scripts\python.exe -m pip install -r penv-before.txt`.

Change log
----------

### 2026-12-23

- `instaloader` 4.15.3 to 4.16.1: 4.16 and 4.16.1 fix reading posts and profiles (`Profile.get_posts()`,
  `Post._obtain_metadata()`), signed in and signed out. Published 2026-11-29 (24 days), same authors, still
  needs only `requests`, no advisory on OSV. Its lowest Python is now 3.10 (was 3.9), which is also this
  project's. The diff against 4.15.3 (6 files) talks to the same hosts as before and adds no file writes or
  program calls. The lowest version in `pyproject.toml` stays 4.15.3. `pip check` clean, full suite 443 tests
  passed before and after (51 skipped); `scripts/smoke.py --only instagram` saved both links without a
  sign-in.
- `gallery-dl` 1.32.16 to 1.32.22: six releases of site reader updates, with six new readers. Published
  2026-12-04 (19 days), same author and home page, still needs only `requests`, no advisory on OSV. Outside
  the site readers the diff is type checks and a strict configuration option; nothing new runs a program.
  1.32.23 came out on 2026-12-22 and is left until it has been out for two weeks. `pip check` clean, full
  suite 443 tests passed before and after (51 skipped); `scripts/smoke.py --only bluesky` saved its link.
- `certifi` 2026.10.18 to 2026.11.20 (CA bundle), which yt-dlp 2026.12.6 asks for (2026.10.19 or newer).
  Published 2026-11-20 (33 days), built by certifi's own release workflow like 2026.10.18, no dependencies,
  and no advisory on OSV affects it. The newest advisory, GHSA-6q48-6c7w-9gw2 of 2026-10-20 (emSign), was
  fixed in 2026.10.18; upstream then put back the one emSign root that was not affected
  (`emSign Root CA - G1`, in 2026.10.19). This version also drops five roots: Buypass Class 2 and Class 3,
  Certigna, QuoVadis Root CA 1 G3 and 3 G3. Only the bundle and the version number differ from 2026.10.18.
  The owner approved it on 2026-12-23. `pip check` clean, full suite 443 tests passed before and after
  (51 skipped), and each platform's site still verifies against the new bundle.
- `yt-dlp` 2026.8.19 to 2026.12.06, with `yt-dlp-ejs` 0.8.0 to 0.9.0, which it pins. Both are built by
  yt-dlp's own release workflows (PyPI attestations, as for the versions before); 2026.12.06 was published
  2026-12-06 (17 days) and 0.9.0 on 2026-12-05 (18 days), and no advisory on OSV affects either. Four
  releases of site reader updates; in the core, 2026.12.06 stops sending `Authorization` and
  `Proxy-Authorization` headers on a redirect. The owner approved the three together on 2026-12-23.
  - Since 2026.10.26 yt-dlp needs Python 3.11 or newer, so `requirements.txt` does too. `pip install .` on
    Python 3.10 still works and gets 2026.10.21, the last version for it, so the lowest version in
    `pyproject.toml` stays.
  - The pin is written `2026.12.06` because that is how the package's own metadata spells it, and
    `scripts/snapshot_env.py` copies it; pip reads it as 2026.12.6.
  - Deno 2.9.7 is still enough (yt-dlp asks for 2.3.0 or newer).
  - 2026.12.12 was 10 days old and is left until it has been out for two weeks.
  - `pip check` clean, full suite 443 tests passed before and after (51 skipped). `scripts/smoke.py` with no
    sign-ins gave the same results before and after: YouTube, X, TikTok and Facebook saved, the two expected
    failures as expected, and Reddit (asks for a sign-in) and the Google Drive link (reported as private; see
    the gdown entry below) failed both times. Instagram and Bluesky saved after.
- `gdown` 6.4.2 to 7.0.1, a new major version and one day old, approved by the owner on 2026-12-23 as a named
  exception to the two-week wait because it is the security fix. Built by gdown's own release workflow (PyPI
  attestation, as for 6.4.2), same author, same requirements, both wheel hashes checked against PyPI.
  - Why: the weekly canary (issue 57) failed on the Google Drive link since 2026-11-09. The file was not
    private. Google began answering the old download address of Docs, Sheets and Slides with a 404, and
    gdown 6.4.2 reads that as a refusal; 6.5.2 fixed it. The canary's run with the newest downloaders saved
    the link with 6.5.2 and with 7.0.0.
  - Security: 7.0.0 fixes GHSA-67r3-jh7p-m76q (a download that takes its name from Drive replaced an
    existing file of that name) and 7.0.1 fixes GHSA-xfj4-472c-h7rp (`cached_download` on Windows). The app
    was not exposed to either: every download goes to its own new staging folder and is then moved without
    replacing anything, and the app does not call `cached_download`.
  - Read: the whole diff from 6.4.2 (6.5.0, 6.5.1, 6.5.2, 7.0.0, 7.0.1). It talks to the same hosts and adds
    no program calls. What changes for callers: a current Chrome User-Agent by default, partial files end in
    `.gdown.part`, a file whose name Drive picks is saved as `NAME.1` instead of replacing `NAME` unless
    `clobber=True`, and a folder saved under its Drive name fails if that path exists. The app passes no
    User-Agent, treats anything ending in `.part` as temporary, never passes `clobber`, and gives folders an
    explicit path, so none of this changes what it does.
  - One code change: gdown 7 words a refused Docs, Sheets or Slides export without the word "permission", so
    `'anyone with the link'` is now one of the hints that turn a refusal into the app's "This file is private"
    message. Two tests added.
  - `pip check` clean; full suite 443 tests passed before, 444 after (51 skipped). Real downloads through the
    app, no sign-in, before and after: the example spreadsheet failed, then saved; gdown's example folder
    failed on its three Google Docs files, then saved all 332 files; a plain file saved both times; a link
    that really is not shared gave the "private" message both times. A second run into the same folder
    reported both links as already saved. `scripts/smoke.py` after: every link as expected except Reddit,
    which asks this network to sign in.

### 2026-12-13

- `filelock` 4.2.1 to 4.3.0, which fixes the 30 open advisories (60 Dependabot alerts, one per requirements
  file; 6 medium, the rest low; among them GHSA-jcf5-mpj4-xfg8, GHSA-fmp2-7mgr-gp5h, GHSA-22wc-j8c9-7gxg,
  GHSA-c7vg-7rqj-fjhq, GHSA-cx2x-xp53-fq3w). Published 2026-11-22 (21 days), same owners (tox-dev), no dependencies, no advisory of its own on OSV. Only
  gdown uses it. The diff is a large internal rewrite of the lock code (OS calls through ctypes, no network or
  subprocess use). `pip check` clean, full suite 443 tests passed before and after (52 skipped).

### 2026-12-03

- Security fixes for open Dependabot alerts, each the fixed version named in the advisory and with no
  advisory of its own on OSV: `certifi` 2025.8.3 to 2026.10.18 (CA bundle; GHSA-6q48-6c7w-9gw2), `brotli` 1.2.0
  to 1.2.1 (GHSA-9v8h-qqgm-4m35), `pyasn1` 0.6.4 to 0.6.5 (four decoder advisories), `oauthlib` 4.0.0 to 4.0.1
  (GHSA-3jp2-3mrg-2vxc; server-side device flow, which this app does not use). `pip check` clean, full suite
  443 tests passed before and after (51 skipped).
- The new major versions, approved by the owner on 2026-12-03, one at a time with the full suite after each
  (443 OK, 51 skipped, every time): `soupsieve` 2.9 to 4.0 (8 alerts; only Beautiful Soup uses it, and the app
  calls no CSS selectors; 4.0 stops selectors reaching into `template` and `iframe` contents), `filelock` 3.32.7
  to 4.2.1 (26 alerts; only gdown uses it, with no upper bound), `setuptools` 83.0.0 to 84.1.0 (build only,
  for PyInstaller; the CI Windows build checks it).

### 2026-10-11

- `google-auth` 2.40.3 to 2.61.0, for "Connect with your own Google Cloud project". Its signing code now uses `cryptography` (added, 50.0.2, which has no open alerts) instead of `rsa` and `cachetools`, which were removed from `penv` as nothing else needs them. `google-auth-oauthlib` 1.5.0 stays; it accepts this version.

### 2026-10-10

- `instaloader` 4.15 to 4.15.3 (and 4.15.3 as the lowest version in `pyproject.toml`): Instagram changed its API and 4.15 failed every post with "JSON Query to graphql/query: Expecting value"; 4.15.3 fixes post metadata fetching. The app now also falls back to yt-dlp with the same sign-in when Instaloader fails, and the daily update check covers Instaloader.
- Replaced PyDrive2 for "Connect with your own Google Cloud project": the app now uses Google's own `google-auth` with `google-auth-oauthlib` 1.5.0 (adds `oauthlib` 4.0.0 and `requests-oauthlib` 2.0.0) and calls the Drive v3 API directly. Removed from `penv` with it, as nothing else needs them: PyDrive2, oauth2client (no longer maintained), google-api-python-client, google-api-core, google-auth-httplib2, googleapis-common-protos, proto-plus, protobuf, httplib2, pyparsing, uritemplate, pyOpenSSL, cryptography, PyYAML and six. This also closes the cryptography and pyOpenSSL alerts that PyDrive2's pins blocked.
- Security updates from Dependabot alerts: `urllib3` 2.5.0 to 2.8.0, `requests` 2.32.4 to 2.34.2, `httplib2` 0.31.0 to 0.32.0, `idna` 3.10 to 3.20, `pyasn1` 0.6.1 to 0.6.4, `protobuf` 6.32.1 to 6.33.6 (the Google libraries need protobuf below 7), `soupsieve` 2.8 to 2.9, `filelock` 3.19.1 to 3.32.7 (kept on 3.x), `setuptools` 80.10.2 to 83.0.0, and pip itself to 26.2.1 in `penv`.
- Not updated: `cryptography` stays at 43.0.3 and `pyOpenSSL` at 24.2.1, although alerts ask for 49 and 26. PyDrive2 1.21.3, the newest release, requires `cryptography<44` and `pyOpenSSL<=24.2.1`, so pip cannot install the fixed versions next to it (CI and the Windows app install from pyproject.toml). The app uses them only through PyDrive2 for "Connect with your own Google Cloud project"; downloads use Python's own TLS, not pyOpenSSL.
- Added the rest of yt-dlp's `default` extra to `penv`: `brotli` 1.2.0, `mutagen` 1.48.1, `pycryptodomex` 3.24.0 and `websockets` 17.2 (yt-dlp itself unchanged at 2026.8.19). Some sites need websockets (live streams) or pycryptodomex (encrypted streams); `pip install ".[all]"` and the Windows app already had them.
- Added `gallery-dl` 1.32.16 for image posts (photo-only X posts, carousels, Reddit, TikTok and Facebook photos) and Bluesky. It is GPL-2.0-only, so the app runs it as a separate program and never imports it.

### 2026-10-09

- `gdown` 5.2.1 to 6.4.2: version 6 accepts a cookies file, which Google Drive sign-in needs. It also dropped the `fuzzy=` argument; the app passes it only to versions that still have it, so 5.x keeps working for public links.
- Added `pywebview` 6.2.1 for "Sign in here", with `bottle` 0.13.4 and `proxy_tools` 0.1.0, and on Windows `pythonnet` 3.2.1 and `clr_loader` 0.3.1. On Windows it uses Microsoft's WebView2 Runtime, which Windows 11 includes.
- `yt-dlp` 2026.2.4 to 2026.8.19, and added `yt-dlp-ejs` 0.8.0: since 2025.11.12, yt-dlp needs a JavaScript runtime and this component to read YouTube.
- Removed from `requirements.txt`: PyInstaller and the packages only it needs (`pyinstaller-hooks-contrib`, `altgraph`, `pefile`, `pywin32-ctypes`), which are for building the Windows app (`scripts/build_exe.py`); and `greenlet` and `decorator`, which nothing uses. They stay installed in `penv`.

External programs
-----------------

- **Deno** 2.9.7 (`winget install DenoLand.Deno`): the JavaScript runtime yt-dlp needs for YouTube.
- **ffmpeg** 9.0.2 (`winget install Gyan.FFmpeg`): merges the best video and audio into one file. Without it, the two streams are saved separately.
- **Firefox** (`winget install Mozilla.Firefox`): only for "Use my Firefox sign-in"; not needed otherwise.
