# Changelog

All notable changes to Oreloj are documented here.
Format: [date] — what changed and why.

---

## 2026-11-17 — day / night look

### Changed
- **Day look (new default)** matches the physical globe: blue ocean, countries in political colours (neighbours always differ), white interface like the globe's plastic base.
- **Night switch** (header button, "☾ night" / "☀ day"): the same globe with the lights off — deep blue ocean, dark land, navy interface.
- **Follows the real sun**: day/night switches at sunrise/sunset where the visitor is. Rough location from their internet address via get.geojs.io (free, no key), looked up once a day and cached (`localStorage.oreloj_geo`); sun position computed in the page (`orelojSun` in `<head>`, applied before the page draws so there's no flash). No location / offline (e.g. setup Wi-Fi): day 07:00–19:00 local time. A tap on the switch overrides until the next sunrise or sunset, 12 h max (`localStorage.oreloj_theme_override`). Rechecked every 5 min while open.
- **Logo** now in Chewy (rounded, toy-like), all capitals, plain ink — red wavy underline removed. Font self-hosted in `vendor/fonts/` (Apache 2.0) so it works offline.
- **Toy look for the header** (direction A): player box, play button, toolbar buttons and side-panel button get chunky dark outlines with a raised bottom edge, Chewy labels and one globe colour per button (discover yellow, random love pink, day/night blue, add radio green). At night the buttons turn into coloured outlines. On phones the buttons show icons only.
- **Volume is now a ray dial**: 10 rays round a sun by day, 10 stars round a moon at night (the moon fills from new to full as it gets louder). Tap a ray, drag round, scroll or use the arrow keys; tap the sun/moon to mute and back. The hidden `#vol` range is still the value the rest of the code reads.
- **Tilted globe on a dot grid**: the globe leans 20° (`GLOBE_TILT`); dragging still spins it round its own axis. Behind it a very faint dot grid (`--grid-dot`), and the axis is a single faint grey dashed line through the poles, drawn behind the globe and running off both edges of the screen (no N / S) — all kept almost invisible on purpose.
- **Station markers are dice pips**: tiny rounded squares, each with its own slight tilt. White = normal, pink with a red heart = favourite, red with a white play triangle = playing (bigger, with a pulsing outline), yellow = selected (bigger), blue = dead stream. States are drawn on top in crowded areas. The pulse is a small CSS-animated layer (`#play-pulse`) so the globe isn't redrawn every frame; it stays still for people who turn off motion. The list dots are tilted squares too.
- **Phone setup page** (`setup.html`, opens on the globe's setup Wi-Fi) in the same toy look: Chewy "ORELOJ setup" title and headings, outlined cards with a raised edge, rounded fields, green "Join" / "Pair nearest speaker". Follows the same day/night as the main page (shares the choice when opened at oreloj.local; clock on the setup Wi-Fi).
- **Phones (main page)**: the player box gets its own full-width row under the logo and the three keys, so station names fit. Fixed the globe being small and stuck to the left on phones (it measured its space before the side panel finished sliding away) — it now re-measures whenever its area changes size.
- **Globe-owner lists** (zones, presets, system): action tags as pastel Chewy pills, preset numbers as round yellow keys, codes and hints in Fredoka; old dark greys that vanished at night replaced.
- **Favicon**: yellow toy key with the globe inside (matches the dice keys). `vendor/icons/`: `favicon.svg` (sharp at any size), `favicon-32.png` (older browsers), `icon-192.png` (Android), `apple-touch-icon.png` (iPhone home screen, on the warm day background). Linked from `index.html` and `setup.html`.
- **Icon-only toolbar keys**, all 40 px: discover is a yellow die (dots), random love a pink die with red hearts for pips, day/night a round blue key with a moon by day / sun at night (what a tap switches to). Dice tilt a little and wiggle on hover.
- **Station box as a toy card**: band in the station's country colour (from the globe) with the name in Chewy, place in Fredoka, round heart sticker, edit and preset keys; description in Fredoka, website as a small pill, big red "play" key (dark when stop, dashed blue when the stream is dead). Preset slots are round number keys.
- **Country panel, add/edit radio, export, preset and zone boxes, owner sections, update banner, badges, version tag** restyled to match: outlined cards with a raised edge, Chewy headings and buttons, Fredoka text, rounded fields, green "save", outlined "cancel", red "delete".
- **Side panel as toy cards**: every station is a rounded card with a dark outline and raised edge (light yellow for the one playing; yellow outline at night), name in Chewy, city in Fredoka, a round heart sticker to like/unlike, and a dot in the colour its country has on the globe. Edit pencil appears on hover (always on touch screens).
- **Slim search + continent chips**: smaller rounded search field. Continent chips (All, ♥, Europe, Africa, Americas, Asia, Oceania — only those with stations) slide out when the mouse is over the search, or via the little globe button on phones; they stay visible while a filter is on (globe button turns yellow). Continent comes from the existing `isoOfStation` + `ISO_TO_CONTINENT`.
- **Fredoka** self-hosted in `vendor/fonts/` (OFL).
- **Softer day colours**: warm off-white instead of bright white (`--bg #ebe8e1`, `--surface #f4f2ed`).
- ~~Stylus cursor~~ → **hand cursors over the globe**: open hand over the ocean, pointing hand with three little red sound waves over a country or station (click point = fingertip), fist while dragging. PNG files in `vendor/cursors/` with a sharp 2x version for Retina screens (`image-set`), sources as SVG next to them. Hover check runs at most once per frame.
- Ocean is now actually painted (the old sphere fill used `clipAngle(180)` and drew nothing — invisible while everything was black).
- Hard-coded dark colours replaced by theme variables (`--on-text`, `--line`, `--active-bg`, `--shadow`).

---

## 2026-11-04 (part 5) — stream audit + "check streams"

### Fixed
- **Stream audit**: tested all 321 stream URLs (Oreloj 1, stations.csv, BUILT_IN). Repaired 27 stations whose stream had moved (radiocult slugs, Airtime Pro shutdowns, radiojar/zeno 404s, BUILT_INs with no stream) and the two presets pointing at them. Veneno's BUILT_IN stream was an unrelated station.
- **Removed** stations with no working stream anywhere: Drama Radio (café video, not radio), Estéreo Centro + Vibra FM (radio.garden-only), Radio Habana Cuba, Dublab BCN, Let Him Cook, Red Light Radio (closed). On Oreloj 1 also Boxout FM, Pound & Yam, Seoul Community Radio, Inter FM 897, The Lot Radio (video-only; kept on the website, where hls.js plays it).

### Added
- **`check_stations.py` rewritten** as the one shared checker: stdlib only (no pip), real audio check (16 KB must arrive), HLS / .m3u / .pls / old SHOUTcast "ICY" servers, lenient retry for broken certificates, player-then-browser user agent, one retry before "dead". Flags (!) streams that play on the globe but not on the https website. `--builtin index.html`, `--json`, `--previous`.
- **"check streams" button** (control page → system → streams): `POST /api/streams/check` runs the checker on the globe over its stations + presets (~30 s); `GET /api/streams/health` gives progress + last report (`stream_health.json`, runtime, git-ignored). Dead stations are listed (click → opens the station) and painted blue on the map and in the list.
- **Nightly GitHub check** (`.github/workflows/stream-check.yml`, free on a public repo): publishes `stream-health.json` to gh-pages; the public site paints stations blue after 2 failed nights in a row; `tools/stream_issue.py` keeps a "Dead streams" issue open/updated/closed (GitHub emails on changes).

---

## 2026-11-04 (part 4) — dead stations no longer stop a country from playing

### Fixed
- **Tapping Mexico often gave "off air"** — El Recreo FM's stream answers 503 (dead), and it's one of Mexico's two favourites, which are always tried first. Any dead stream made the globe give up, even with other working stations for that country.

### Changed (`globe.py`)
- **Fallback running order**: a country tap now tries favourites (shuffled), then the country's other stations, then Radio Browser — moving on silently (the tuning static keeps playing) when a stream dies or stays silent for 12 s. "This station seems to be off air" only if everything fails.
- **Dead-station memory** (`dead_stations.json`, runtime, git-ignored): a station that failed goes to the back of the queue for 6 hours, so later taps don't wait on it. It counts as alive again as soon as it plays.
- **Discover / random love** skip recently dead stations and fall back too; if a replacement comes on air, the globe says its name.
- A new tap during a fallback always wins (play lock).

---

## 2026-11-04 (part 3) — a natural voice

### Added
- **New voice** — Piper `en_GB-alan-medium` (calm British male, slowed 12 %), picked by ear from five samples. Replaces espeak for everything the globe says: countries/regions, station names, presets, "No station found", favourites, the setup/Wi-Fi messages.
- **Pre-recorded phrase library** `voice/en_GB-alan-medium.tar.gz` (544 phrases, 4.4 MB, Opus) made by `tools/render_voice.py` from globe.py's own `speak("…")` texts + calibration.csv + stations.csv + presets. globe.py unpacks it at startup when it changes → instant playback, no work for the Pi 3.
- **New phrases** (new station, Wi-Fi name, setup password…) are recorded on the globe with Piper the first time and kept in `voice-cache/` — after `bash ~/globe/install-voice.sh` (optional, no sudo, ~150 MB download). Without it those few phrases fall back to espeak.
- The setup Wi-Fi password is never pre-recorded (the pack is public).

---

## 2026-11-04 (part 2) — setup mode fixes from the first real run (Oreloj 1)

### Fixed
- **Empty network list in setup mode** (`oreloj-netwatch.py`) — right after boot, or right after the chip stops being the setup hotspot, NetworkManager answered the scan with nothing. The scan now asks again (up to 3×) before believing it. Seen on Oreloj 1: the phone page listed no networks at all.
- **"Not found" reported for a network that was there** — only claimed when the scan actually saw other networks.
- **Double-tapped Join** started two attempts back to back. The page now disables Join while a try is running, and the watchdog ignores an identical repeat sent within 5 s (and, if several are queued, only runs the latest).
- **Refresh in setup mode** now really looks again: it closes the setup Wi-Fi for ~20 s, scans, and reopens it (new `/api/wifi/rescan`). Asks for a second tap first, since the phone drops off.
- Reopening the phone page after a failed try shows what went wrong ("Last try: couldn't join … The password seems wrong.").
- `install-setup-mode.sh` also restarts system-level `admin`/`globe` services on older globes.
- **Bluetooth scan found nothing** (Oreloj 1, K3 speaker in pairing mode): today's scan only trusted `bluetoothctl`'s live output, which stayed empty there. It now asks `bluetoothctl info` for every device while discovery is still running (signal strength = in range), and also lists remembered devices like before, so it never shows less than the old scan. Pair nearest speaker also tries nearby devices that don't announce themselves as audio (some speakers only do after pairing), and says what it heard if it fails. `/api/bt/power` reports what the last scan saw.
- **"Connected to K3" but the speaker kept blinking, and K3 wasn't even paired afterwards.** The globe paired, then restarted its audio stack (~3 s) before connecting — K3 drops a fresh pairing when no connection follows quickly. Now: pair → trust → connect at once → rebuild audio → reconnect, and only report success after checking the speaker really is connected. Otherwise it says what went wrong.

---

## 2026-11-04 — setup mode: change Wi-Fi or speaker from a phone, any time

### Added
- **Wi-Fi watchdog** (`oreloj-netwatch.py`, root service, replaces `oreloj-hotspot.sh`). Owns the Wi-Fi chip. No known Wi-Fi after 60 s at boot, Wi-Fi gone for 2 min, or a pen tap on the new **setup** spot → opens the globe's **setup Wi-Fi** (`Oreloj-1`, `Oreloj-2`… from the hostname), now **WPA2 password-protected** (the old `oreloj` hotspot was open). In setup mode it re-tries known networks every 3 min, but never while a phone is on the setup page. The old version only checked once, 20 s after boot.
- **Safe network switching** — a new network is tried under a temporary profile; a wrong password or wrong name rolls back to the previous Wi-Fi (or reopens the setup Wi-Fi) instead of leaving the globe stranded.
- **The globe talks you through it** (`globe.py`): "Setup mode. Join the Wi-Fi called Oreloj 1, the password is…", "Joining…", "Connected to … All good.", "The password seems wrong.", "Back online."
- **Phone setup page** `/setup` (`setup.html`) — opens by itself when a phone joins the setup Wi-Fi (captive portal: DNS answers every name with the Pi, admin.py also listens on port 80). Wi-Fi list, other/hidden network, saved networks with Forget, Pair nearest speaker, paired speakers with Connect/Forget.
- **SD-card files** on bootfs: `oreloj-wifi.txt` (type a Wi-Fi name + password on any computer; applied at boot, then wiped) and `oreloj-setup.txt` (setup Wi-Fi name/password, editable).
- **New pen actions**: `setup_mode`, `say_address` (reads out `oreloj.local` + the IP, for when `.local` doesn't resolve), `pair_speaker` (pairs the nearest speaker in pairing mode). Assign them in the Actions panel like the others.
- **API**: `/api/net`, `/api/net/setup`, `/api/net/leave`, `/api/wifi/forget`, `/api/bt/pair-nearest`, `/api/bt/forget`, and `/api/now` (the live mirror + "tap pen to assign" in index.html polled it, but it was missing from admin.py).
- `install-setup-mode.sh` — one `sudo` command per globe; safe to re-run. Removes the old open hotspot.

### Changed
- `http://oreloj.local` works without `:5000` (port 80, via `net.ipv4.ip_unprivileged_port_start=80`).
- Public site shows a hint pointing globe owners to `http://oreloj.local` — browsers block the https site from reaching the globe, which is why "globe owner" mode often didn't appear there.
- Bluetooth scan results are sorted by signal strength and only list devices actually in range.

### Deprecated
- `oreloj-hotspot.sh` / `.service` — replaced by the watchdog; the installer disables it. Kept for now (it stands down when netwatch is present) so a globe that pulls this update before running the installer keeps a fallback.

---

## 2026-10-25 — control page works offline, new repo address

### Fixed
- **Globe now draws with no internet** (`index.html`, `admin.py`, new `vendor/`) — the map library (d3), world outline, topojson helper, hls.js and the Space Mono / Syne fonts are served by the Pi itself via a new `/vendor/` route, with pinned CDN fallbacks. Before, all of these came from unpkg/jsdelivr/Google Fonts, so in hotspot setup mode (phone joined to the "Oreloj" network, no internet) the globe never appeared. (The 2026-05-25 attempt at this was reverted the same day and never had a Pi route.)
- **Old repo address removed** — the "update available" check and the Push-to-GitHub default still pointed at `n8b2bp67qj-collab/oreloj`; now `oreloj/oreloj.github.io`. A previously saved old name in the browser is upgraded automatically. SETUP.md clone URL, CLAUDE.md and USER_GUIDE.md fixed too.

---

## 2026-07-16 (part 2) — multi-globe support

### Changed
- **`PI_BASE` hostname gate** (`index.html`) — now treats *any* `*.local` hostname as "running on the Pi itself", so the same file works unchanged on `oreloj2.local`, `oreloj3.local`, … Previously only `oreloj.local` qualified; a second globe's UI would have talked to the first globe's API. Public GitHub Pages site still targets the primary globe.
- **`SETUP.md` rewritten** as a complete provisioning guide: admin UI + services, git clone instead of scp (enables the admin UI's `git pull` update path on fresh Pis), hotspot + bt-autoconnect units, unique-hostname rule for multiple globes, per-device vs shared data files.

---

## 2026-07-16 — full Community Radio Index import

### Added
- **65 more CRI stations** (`stations.csv`) — the remaining working, identity-verified streams from community-radio-index.com, mostly deepening already-covered countries: UK +13 (Resonance FM, Clyde Built, Subtle, Kindred, Sister Midnight…), Netherlands +6 (Echobox, Operator, Radio Worm's siblings), USA +8 (BFF.fm, KFAI, KDRT, KUAA, KUCR), New Zealand +4 (95bFM, RDU), France +6 (Tsugi, Radio Panik's cousins, Rinse France), Germany +6 (Radio X Frankfurt, Corax, radio.syg.ma)… Total: **285 stations**.
- Reform Radio, RadioActive.FM 88.6 and Lusophonica rescued with corrected stream URLs (CRI's were stale; confirmed via Radio Browser cross-reference).

### Rejected during verification (~40)
- CRI's own map shows 317 pins, but **105 have no stream in their API** (website-only listings) and **48 more are dead** — parity with their pin count is impossible for *playable* stations.
- Impostor streams caught by ICY identity checks: 5 stations pointing at Slovak "Fun Radio", 4 at Dutch "Ice Radio", plus Planet Wax→German Planet Radio, Hotel Radio Paris→Hotel Costes, Radio X Basel→Radio X Cagliari, "Disco Duro Venezuela"→Italian Euro Disco, and three stations sharing one anonymous msvdn CDN URL.

---

## 2026-07-15 (part 2) — world coverage

### Added
- **84 new countries covered** (`stations.csv`) — one verified station each, curated for the community/university/ad-free brief where available: Radio Študent Ljubljana (Europe's oldest student radio), Kanal 103 Skopje, Radio NABA→XO.FM Riga, USMARADIO San Marino, Yarmouk University FM Jordan, Campus 103.7 Malta, Shih Hsin University Taipei, Radio JKKNIU Bangladesh, GugakFM Seoul, Hà Nội Community Radio, Radio 1 Praha, Radio Ultra Moscow, Rondó Reykjavík, Radio 100,7 Luxembourg, Babel Montevideo, Radio Ndeke Luka Bangui, Femme Pawa Vanuatu, UpBeat Palau, Radio Kiribati… Total: 220 stations, 150 countries.
- Every candidate was **stream-probed AND identity-checked** — Radio Browser is full of impostors (one Quran stream registered under 28 countries; "Offshore Radio" claiming the Marshall Islands; Mexican Exa FM claiming Andorra/Angola). ~40 such fakes rejected.
- `COUNTRY_TO_ISO` (globe.py) + `STATION_COUNTRY_TO_ISO` (index.html) extended accordingly (73/82 new entries).

### Known gaps (no suitable/live stream found)
Samoa, Andorra, Afghanistan, American Samoa, Bahrain, Bhutan, Botswana, Congo-Brazzaville, Cyprus, Djibouti, Egypt, Fiji, Micronesia, Gabon, Gambia, Guinea, Eq. Guinea, India, Kuwait, Kazakhstan, Liberia, Lesotho, Montenegro, Monaco, Marshall Is., Mauritania, Nauru, PNG, Philippines, Qatar, Solomon Is., Singapore, Somalia, São Tomé, Eswatini, Tajikistan, Timor-Leste, Turkmenistan, Tonga, Tuvalu, Comoros — these fall back to the live Radio Browser lookup at tap time.

---

## 2026-07-15

### Added
- **22 new stations across 16 new countries** (`stations.csv`) — Austria, China (Hong Kong), Croatia, Finland, Hungary, Indonesia, Kenya, Lithuania, Norway, Romania, Serbia, South Africa, Switzerland, Turkey, UAE + fixes for Japan, Greece, Ukraine, Thailand. Sourced from community-radio-index.com, every stream verified live AND identity-checked via ICY metadata (8 CRI records pointed at the wrong station's stream and were rejected).
- **HLS playback** (`index.html`) — `.m3u8` streams now play in Chrome/Firefox via lazy-loaded hls.js (The Lot Radio, RNE Radio 3, Hong Kong Community Radio). Safari and Pi mpv already handled them natively.
- **COUNTRY_TO_ISO additions** (`globe.py`) — Mexico, Belize, Bahamas and "United States" were missing, so their CSV stations were silently skipped on the Pi; also added all new countries + spares (Iceland, Latvia, Jordan, Taiwan, Vietnam…). Website `STATION_COUNTRY_TO_ISO` extended to match.

### Fixed
- **10 dead stream URLs replaced** (`stations.csv`) — Rinse FM, The Lake Radio, Movement Radio, CKUT, La Salsera FM, Radio Nopal, Veneno, The Lot Radio, Radio 3 RNE, 20ft Radio. La Salsera + Veneno also had dead streams hardcoded in `BUILT_IN`.
- **Bangkok Community Radio** — country was "Unknown"; now Asia/Thailand/Bangkok with a real description.
- **Duplicate rows removed** — Belize ×3 (radio.garden cache-buster twins), Radio Habana Cuba (website-as-URL copy), KLPM FM, FM La Tribu.

### Removed
- **13 dead stations with no working replacement** — Pound & Yam, Poolsuite FM (expired signed URL), Drama Radio (malformed Vimeo URL), Inter FM 897, Boxout FM, Seoul Community Radio (moved to video-only), Radio JGM, Radio U, Radio Otoro, Radio Guarajambala, La Voz Del Niquel, Radio Punctum, Chwiti Web. Their countries keep coverage via other stations or the Radio Browser fallback. Also dropped from `BUILT_IN` where present.

---

## 2026-06-10

### Added
- **FM tuning static** (`globe.py`) — a soft, synthesized radio-static loop (`sounds/tuning.wav`, generated on first run) starts the instant a country is tapped and is cut by a watchdog the moment the stream actually produces audio. Covers the announce/connect gap like the website's white-noise effect.
- **Off-air announcement** (`globe.py`) — if the player dies or produces no audio within 12 s (webpage URL, 404, dead host), the globe says "This station seems to be off air" instead of failing silently, kills the stuck player and clears state.
- **Station health-check** (`check_stations.py`) — probes every `stations.csv` stream URL concurrently and flags webpages, HTTP errors, timeouts and non-audio responses. Exit code 1 when something is broken (cron-friendly). First run: 110/131 healthy.
- **Bluetooth auto-reconnect** (`bt-autoconnect.service` + `.timer`) — user systemd timer (every 2 min, 30 s after boot) connects any paired-but-disconnected speaker. The Pi no longer waits for the speaker to initiate.

### Changed
- **Re-tap behaviour** (`globe.py`) — tapping the country already playing no longer re-announces its name or restarts the stream: it cycles to another of that country's stations (favourites first); with a single station it just keeps playing.
- **BT pairing is verified** (`admin.py`) — `/api/bt/pair` re-checks `Paired: yes` via `bluetoothctl info` (pair output alone can lie — Bose drops bonds silently when its device list is full), reports honestly, and auto-rebuilds the PipeWire combine sink with all paired speakers so newly paired speakers receive audio without manual config. `/api/bt/connect` does the same for speakers paired outside the UI.

### Fixed
- **Radio Alhara stream URL** (`stations.csv`) — `radioalhara.net/stream` is a webpage; replaced with the real RadioJar stream.

### Device-side (documented for reference, not in repo)
- Wi-Fi: cloud-init's instance-id is pinned in `cmdline.txt` (`ds=nocloud;i=…`) — bump it there, not in `meta-data`, to re-apply `network-config`. The "Freebox Bestron " SSID ends with a real trailing space.
- Bluetooth audio on headless: `~/.config/wireplumber/wireplumber.conf.d/80-bluez-headless.conf` disables seat-monitoring; lightdm disabled (its greeter session's pipewire stole BT endpoints); rogue *system-level* `admin.service` disabled (it squatted port 5000 and made the user unit crash-loop).

---

## 2026-05-25

### Added
- **Volume persistence** (`globe.py`) — `_current_volume` is now saved to `volume.json` on every change and loaded at startup. Volume no longer resets to 80 after a service restart.
- **"Stream lost" detection** (`globe.py`) — the main loop now monitors mpv every second. If mpv exits unexpectedly (station offline, network drop), globe.py speaks "stream lost" via TTS and clears the playback state cleanly.
- **Local D3 + topojson** (`d3.min.js`, `topojson-client.min.js`) — downloaded and bundled with the project (273 KB + 7 KB). Globe map now renders fully offline without depending on unpkg CDN.

### Changed
- **`admin.service` converted to user systemd unit** — was a system service (`User=oreloj`, `WantedBy=multi-user.target`), now matches `globe.service` style (`%h` paths, `WantedBy=default.target`). Installed on Pi at `~/.config/systemd/user/admin.service`, enabled for boot, replaces the previous bare-process approach. Admin UI now auto-restarts on crash.
- **`index.html` script tags** — `<script src="d3.min.js">` and `<script src="topojson-client.min.js">` (local paths, no CDN).

---

## 2026-05-24

### Added
- **Country-tap cycling** (`globe.py`) — tapping a country now steps through stations in a fixed order instead of picking randomly. Order: presets matching that country (slot 1→6) → liked stations → other stations → random API fallback. Tapping a different country or waiting 25 s resets the sequence to the top. Each tap within the sequence plays the next station ("channel button" behaviour).
- **`build_country_playlist()`** (`globe.py`) — new function that builds the ordered playlist for a tap, resolving preset-to-country via stored `iso` field or URL/name matching against `stations.csv`.
- **`DELETE /api/stations/by-key`** (`admin.py`) — new endpoint to remove a station by stable key (stream URL, or name if URL is empty). Used by the website when deleting stations so the Pi stays in sync.
- **`piDelete()` helper** (`index.html`) — mirrors `piPost()` but sends a DELETE with a JSON body. Used by station deletion and future key-based removes.
- **Pi-authoritative sync (`pollPi`)** (`index.html`) — replaces the one-shot `syncFromPi()`. Runs once on load and every 20 seconds. Reconciles local custom stations against Pi using a `_piOrigin` tag: adds Pi-side additions, updates changed fields, removes Pi-side deletions, and pushes locally-added stations up to the Pi on reconnect.

### Changed
- **`DEBOUNCE_SEC` 2.0 → 0.5** (`globe.py`) — allows deliberate "next station" taps (~1 s apart) while still suppressing the pen's accidental double-reads from a single physical touch. Added `CYCLE_RESET_SEC = 25`.
- **`POST /api/stations` is now an upsert** (`admin.py`) — matches by URL Link first, then Radio Station name. Updates the existing row in place if found; appends only if new. Eliminates duplicate rows from repeated syncs. Returns `{ok, added, updated}`.
- **`PUT /api/presets/<slot>`** (`admin.py`) — now accepts optional `iso` field (ISO 3166-1 alpha-2 country code), stored in `actions.json` so `globe.py` can match presets to countries without URL scanning.
- **`saveStation()` pushes all edits to Pi** (`index.html`) — previously only new stations were sent to the Pi. Now edits to custom stations and built-in overrides are also upserted via `POST /api/stations`.
- **`deleteCurrentEdit()` deletes from Pi** (`index.html`) — calls `DELETE /api/stations/by-key` so deletions made on the website propagate to the Pi's `stations.csv`.
- **Preset modal captures country code** (`index.html`) — when a station is selected from the Radio Browser search in the preset modal, `s.countrycode` is stored as `_pmIso` and included in the `PUT /api/presets/<slot>` body as `iso`.

---

## 2026-05-21

### Added
- **"Update available" banner** — when `oreloj.local:5000` is open, the UI silently checks GitHub's latest commit date against the Pi's deployment timestamp (admin.py file mtime). If GitHub is ahead, a `▲ update available` banner appears at the top of the sidebar with an "update now" button. Only visible in Globe Owner tier.
- **`calibration.csv` added to GitHub repo** — this file maps 316 pen hex codes to countries and is required by `globe.py` at startup. It was missing from the repo (and from the Pi). Now tracked in git and must be included in Pi deploys.
- **`build_time` field in `/api/status`** — `admin.py` now returns its own file mtime as an ISO-8601 UTC string. Used by the update banner to detect stale deployments.

### Changed
- **`.gitignore` updated** — added `.claude/` (Claude Cowork session data), `*.skill` (Claude plugin files), and `favourites.json` (runtime data that changes with use).

### Fixed
- **Pi was running 6-day-old `globe.py`** — local May 20 versions of `globe.py`, `admin.py`, and `index.html` deployed to Pi and GitHub.

---

## 2026-05-20

### Changed
- `globe.py` — pen code handling, CODE_MAP updates
- `admin.py` — API and admin UI improvements
- `index.html` — UI updates (3200+ line unified public + admin interface)

---

## 2026-05-19

### Added
- `99-globe-hid.rules` — udev rules for HID access without root
- `README.md` — project documentation

### Changed
- `globe.py` — cross-platform support (macOS pynput + Linux evdev)
- `admin.py` — Flask admin server with REST API

---

## 2026-05-15

### Added
- `audio_setup.sh` — PulseAudio/PipeWire combined sink setup (3.5mm + Bluetooth simultaneously)
- `globe.service` / `admin.service` — systemd service files
- `oreloj-hotspot.sh` / `oreloj-hotspot.service` — captive portal for Wi-Fi setup

---

## 2026-05-14

### Added
- Initial commit — `index.html`, `globe.py`, `admin.py`, `stations.csv`, `actions.json`
- Pi standalone build working: tap pen → country detected → stream plays via mpv
