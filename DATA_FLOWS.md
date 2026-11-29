# Fuzzy Studio: data flows (internal reference)

Audit date: 2026-11-29. Source: app source at version base 0.140.0 (Kotlin under `app/src/main/java/studio/fuzzynug/`,
`AndroidManifest.xml`, `app/build.gradle.kts`, `res/xml/network_security_config.xml`, `docs/*.md`, `server/`).
Internal: not linked from any page of the site. The public policy (`privacy.html`) is written from this file.

Ground facts from the code:

- No billing library, no purchase code (no `BillingClient`, no in-app purchase strings). Billing is not active.
- No analytics, crash-reporting or advertising SDK in `build.gradle.kts` or in the code.
- The app does not read the device location (no `LocationManager` / fused location). The location permissions in the
  manifest are only used for Bluetooth LE and Nearby scanning (Android requires them for that on some versions).
- All web traffic is HTTPS except radio / TV station streams, which may be plain HTTP (`network_security_config.xml`).
  Cleartext is blocked for Google domains and radio-browser.info.
- Two things send data to the app's own server (`https://fuzzystudio.app`): FuzzList (the invitation-only community) and
  Fuzz AI (which goes through the same server). Everything else is either on the phone or goes to the third party named.

## Data-flow table

| Feature | Data | Destination | When | Optional? |
|---|---|---|---|---|
| Microphone / USB audio input (Record, live monitoring, Vocal, Ham/Radio REC, Video sound) | Audio from the phone mic or USB interface | Stays on the phone (app storage). Leaves only if the user uploads to Drive, shares via the Android share sheet, sends to FuzzList, or in a Jam relay of notes (no audio is sent in a jam) | While a recording / monitoring page is in use | Yes: permission `RECORD_AUDIO` asked at use |
| Camera (Video page) | Camera frames, recorded video | Stays on the phone. Leaves only through the user's share sheet | While the Video page is used | Yes: permission `CAMERA` asked at use |
| Google Drive (Settings, Samples, Projects, Cloud sync, Records) | Google account name + email (shown in Settings); Drive OAuth token (from Google Play services); folder names / ids / parents of all non-trashed folders in the account (to find the `FuzzyNug Studio` folder tree); metadata and content of files inside `FuzzyNug Studio` (Samples, Projects, Recordings, Exports); song files and takes uploaded by the app | Google (googleapis.com Drive v3, Google Play services sign-in). Nothing goes to the app's own server | On Connect; on a Drive check; on download / upload / sync; every 15 min in the background check for the partner's changes (notification only) | Yes: off until the user connects. Scope requested: `https://www.googleapis.com/auth/drive` (full Drive scope) |
| Background partner check (WorkManager, 15 min) | Reads the Drive song / take list for changes by the other person; FuzzList notifications if signed in | Google Drive; FuzzList server if signed in | Every 15 min while Drive or FuzzList is connected | Only active once connected |
| FuzzList account (Collab, invitation only) | Invitation code, chosen username, password (sent over TLS at sign-in; stored hashed with scrypt), optional email (for password reset), display name given by the owner, device public key (EC P-256, private key stays in the Android Keystore), device name / id, approximate sign-in country (looked up from the IP with a local DB-IP Lite database; IP not stored), app version | App's own server `https://fuzzystudio.app` (OVH dedicated server, region to confirm) | Activation, sign-in, each session (challenge + token) | Yes: needs an invitation; "Later" skips it |
| FuzzList activity tracking | Which tool is open and for how long (spans), takes / saves / exports as single moments, app version. Never: passwords, keystrokes, mic audio, message text, GPS, other apps | Own server; queue sent every 2 min / on background | After sign-in only | Not switchable per item once a member (the gate screen lists it before joining) |
| FuzzList presence | Online / away heartbeat every 20 s, ready-to-jam switch, approximate country | Own server (shown to other members) | While signed in and the app is open | Ready-to-jam is a switch; presence is part of membership |
| FuzzList messages, friends, blocks, rooms, jam invites | Message text, friend requests, blocks, room chat, room recording consent | Own server database (messages stored unencrypted on the server; TLS in transit; not end-to-end encrypted) | When used | Part of membership |
| FuzzList shared songs and takes | Song project files and takes (audio), versions, file hashes | Own server (private blob storage on the server disk, 5-minute signed download links) | When the member taps SHARE or opens a shared song | Yes |
| FuzzList push (Firebase Cloud Messaging) | FCM device token; the server then sends notification text (no message body) through Google | Own server stores the token; Google Firebase Cloud Messaging delivers | After sign-in, only in builds that carry Firebase keys (`FCM_*` build secrets); empty keys = no push | Optional; build-dependent. Android notification permission |
| FuzzList admin (owner only) | Member list, invitations, per-member usage minutes, CSV export of raw events | Own server | Owner only | n/a (owner feature) |
| Fuzz AI (Ask) | The typed request (max 300 chars), a song snapshot (tempo, meter, bar cursor / loop, ids and hashes of Fuzz's own recent tracks, app capabilities; no notes, no track names), a request id | Own server `/ai/plan`. Server may call an AI model provider (Anthropic) only when the words are unclear and a model is set up; then the request text and a small context (instrument / genre of the last part, flags) go to that provider | Only when the user sends a request | Yes. Gate: currently a preview for the owner account only; per-account on/off switch on the server |
| Fuzz AI captions (server side) | Member name + tool names + freshness only, optional AI rewrite | Own server; optional model provider | Server-side, when a card caption refreshes | Server option (needs an API key) |
| Jam (local) | Device / player name, role, tempo, bar-line clock, played notes, ping data, optional source name | Other phones on the same Wi-Fi (UDP broadcast on port 47474, mDNS, TCP / UDP), or phones nearby through Google Nearby Connections (Bluetooth / Wi-Fi Direct; Google Play services) | While Collab > Jam is open / a jam runs | Yes |
| Jam over FuzzList rooms | Jam link (local addresses of the host phone: names, IPs, ports) stored on the room record | Own server (room members only) | When a room invite starts a jam | Yes |
| Health Connect (Human page) | Read-only: heart rate, resting HR, HRV, steps, distance, floors, sleep, oxygen, blood pressure, respiratory rate, body temperature, blood glucose, weight, height, body fat, lean mass, body water, basal metabolic rate, calories, VO2 max, exercise sessions, menstruation, hydration, nutrition (every permission is separate) | Stays on the phone. The code has no path that uploads it (no network call in `health/`). Not saved by the app. The in-app privacy page says the same | While the Human page is open (read about once a minute) with DEMO off | Yes: each permission is granted in Health Connect and can be withdrawn there |
| Weather page | Latitude / longitude of the place picked from the app's built-in place list (not the phone location) | Open-Meteo (forecast, air-quality, marine and archive APIs) | When a place is loaded | Yes (page use) |
| Flights page | Bounding box (min / max lat / lon) around the chosen airport | OpenSky Network `opensky-network.org/api/states/all` | When the radar is open | Yes |
| Transit page | For built-in cities: nothing (shipped in the app). For other cities: a bounding box of the city | Overpass API (overpass-api.de, overpass.kumi.systems), OpenStreetMap data | When a non-bundled city is loaded (result is cached on the phone) | Yes |
| Elements page (live data feeds) | Nothing about the user; plain GET requests with a user agent `FuzzyNugStudio/<version>` and the station / observatory ids the page uses. The server sees the phone's IP | NOAA tides and SWPC, USGS earthquake / volcano / geomagnetism, NDBC buoys, aviationweather.gov, NIST Beacon, NASA DSN and JPL Horizons, GFZ Kp, UK flood monitoring, Hub'Eau (France), JMA (Japan), GeoNet (NZ) | While the Elements page is running | Yes (page use) |
| History page | Nothing (data is bundled in the app) | None | n/a | n/a |
| Radio page | The phone's IP and a user agent `FuzzyNugStudio/<version>` to the directory; the station's own server receives the IP when the stream plays; a "click" is reported to the directory when a station starts | Radio Browser community directory (api.radio-browser.info) and the station's stream host | Browsing and playing | Yes |
| TV page | The phone's IP to the playlist host (about 20 MB directory fetched, cached a week) and to each channel's stream host | iptv-org data via iptv-org.github.io, jsDelivr, raw.githubusercontent.com; stream hosts | Browsing and playing | Yes |
| Ham page (directory) | The phone's IP and user agent to fetch a receiver list | A list served from the app owner's own Cloudflare Worker (`DEFAULT_LIST`), and the hams.live directory (`hams.live`, iua2.net) | When the Ham page loads its list | Yes. The list address can be changed in the app |
| Ham page (listening) | A listener name / callsign the user typed (letters, digits, `/ . _ -`, max 20) sent as `ident_user`, plus the phone's IP, over a WebSocket to the receiver | The volunteer-run KiwiSDR receiver chosen (third-party operator). hams.live receivers only through hams.live's redirect | When the user listens | Yes. A name is required before connecting |
| Samples (library) | Sound files from the user's own Drive folder; phone folders picked by the user | Google Drive (see above); phone storage | On use | Yes |
| Export and sharing | Mixdowns, stems, videos, takes | The Android share sheet: the app the user picks (any app, for example a social or video app) receives the file. The app itself does not talk to YouTube or social services | When the user taps SHARE | Yes |
| Bluetooth / MIDI / USB | MIDI messages, device names | Stay between the phone and the device. BLE scan and Nearby need Bluetooth / Nearby permissions; location permission is declared for older Android versions' scan rules | When a device page is used | Yes |
| Phone storage on the device | Projects, takes, settings, caches, FuzzList keys / tokens, Drive folder ids and account name | App-private storage on the phone | Always | Removed on uninstall / clear data |
| Billing / purchases | None in the code. No Google Play Billing library | n/a | n/a | Not active |
| Analytics / crash reports / ads | None found | n/a | n/a | n/a |
| YouTube / social posting | None. Only the share sheet. Loudness presets for YouTube etc. are numbers only | n/a | n/a | n/a |
| Sample / sound bank downloads from Cloudflare or OVH | None found in the code. Sound banks are inside the APK. The FuzzList server serves the APK to invited members (`/i/<token>/apk`, `/app/apk`) | Own server | When a member downloads the app / an update | n/a |

## Server-side facts (from `server/` and `docs/FUZZLIST.md`)

- Stack: Node 22, SQLite, running on the owner's OVH dedicated server (region: owner to confirm).
- Passwords: scrypt hash. Sign-in uses a device-bound key (Android Keystore). Access tokens last 15 minutes.
- Email (reset links): sent through the server's own SMTP client. The SMTP provider is not named in the repo.
- Retention (from `docs/FUZZLIST.md`): raw activity events 400 days; daily totals 1825 days; messages until the database
  is reset (no auto-delete yet); song versions and takes while the project exists (+30 days after removal, then purged);
  backups: 30 daily snapshots kept locally, then synced off the box by rclone (remote not yet set up by the owner).
- Quota: 5120 MB per member, 500 MB per file.
- Caddy access log is off; server log redacts invitation tokens and signatures.
- Country: derived from the sign-in IP with DB-IP Lite (CC BY 4.0); only the 2-letter code is stored.
- Messages are not end-to-end encrypted; whoever runs the server could read them from the database.

## Unclear — needs owner confirmation

These are left OUT of the public policy until confirmed.

1. **Who the Google Drive account belongs to.** Code comments say "the shared FuzzyNug Google account" and sync is
   written for two people sharing one Drive. Confirm whether each user connects their own Google account (policy now
   assumes: the account the user connects).
2. **Account deletion path for FuzzList.** The code has sign-out (revokes the phone and deletes keys) and the owner can
   suspend / remove members, but no in-app "delete my account and data" action was found. How does a member ask for
   deletion, and does the owner purge messages / activity on request? (Policy now says: contact us; deletion on request.)
3. **Server region and any hosting subprocessors** beyond OVH (docs say "FUZZ to confirm" for the datacentre).
4. **Email delivery provider (SMTP)** for password reset mail, and whether a transactional email service is used.
5. **Off-site backup target** (rclone remote "fuzzbackup", "FUZZ to set up"; Dropbox with encryption is only a
   recommendation in the docs). Until set up, backups are on the same server.
6. **Firebase Cloud Messaging.** Push is built but only on when CI supplies the `FCM_*` keys. Is it on in the tester
   builds? `docs/FUZZLIST.md` (older section) says "no push service is set up"; `docs/JAM.md` (2026-11-26) says it was added.
7. **AI model provider.** Server code can call Anthropic when a key is configured. `docs/fuzz-ai/STATUS.md` says "key set
   and secret rotated" (2026-11-12). Confirm whether it is live, and the retention terms the owner accepted with the provider.
8. **Fuzz AI availability.** It is gated to the owner account (`ai_music:preview`). Confirm that no other tester can use it
   before saying so publicly (policy says it is limited to a preview).
9. **Ham directory list.** `DEFAULT_LIST` points at a Cloudflare Workers address under the owner's account . Confirm this is intended to be called by every user, and what the worker logs.
10. **Cloudflare / OVH sample downloads.** None found in the app code (Drive is the only sample source). Confirm there is
    no other CDN or sample host planned for the release.
11. **Children.** No age gate exists in the app. The policy states the app is not directed to children under 13.
12. **Governing law, company name and a contact email.** The site only has the GitHub profile link as contact. A real
    contact email (and legal entity) is needed before public release.
13. **FuzzList invitation page and password-reset page** (`fuzzystudio.app/i/..`, `/reset/..`) are served by the same
    server and have no third-party scripts (CSP `default-src 'none'`). Confirm they stay private to invited people.
14. **Radio and TV content.** Stations and channels come from community directories; the app does not check rights.
    Counsel should review before a public release.
15. **Data sources with non-commercial terms** noted in `docs/HISTORY.md` (SILSO sunspot data CC BY-NC 4.0), and several
    transit feeds ("check each licence before any paid release" in `licenses/transit_timetables.txt`). These affect
    Credits, not Privacy. Credits marks them "licence to confirm".
16. **Health data wording.** The in-app page says nothing is saved or sent. Confirm that holds for the saved Human scenes /
    exports (the code audit found no write of readings to project files, but it was not traced through every export path).

## Credits audit notes

Kept (not part of Synth Engine 1): FluidR3_GM rendering, MS Basic sound font, Backup Band sample libraries, Lucide / Feather
icons, libebur128 port, Natural Earth, Mini Tokyo 3D data, OpenStreetMap-derived transit, transit feeds, mineral data
(English Wikipedia infoboxes, CC BY-SA 4.0), History datasets, chant texts (public sources), and the open-source libraries
in `app/build.gradle.kts`.

Excluded on purpose (Synth Engine 1 ports, being removed from the app): every entry in the app repo's `licenses/` folder for the
ported synthesizers and their preset packs, the emulation-framework file, and `resources/synthbanks/` (looks like Engine 1
material). None are listed on the Credits page. The names are deliberately not repeated here: this repo is public.
Note for the release build: those files still sit in `licenses/` and `resources/` in the app repo today.
