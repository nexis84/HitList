# SpongeyJon Hit List

<img src="docs/logo.png" width="72" alt="SpongeyJon logo" />

A local-first Twitch Channel Points "hit list" for streamers, built around SpongeyJon's mark and its orange → red → amber palette.

Viewers spend channel points to vote names onto a ranked board. Every accepted redeem updates the OBS overlay, fires a customizable alert, and plays a sound. The streamer runs the whole thing on their own PC — no hosting, no webhooks, no cloud database.

![Connect screen](docs/connect.png)

---

## What works today

- **Desktop app** — Electron shell plus a local Fastify server on `127.0.0.1:5310`.
- **Twitch login** — OAuth Device Code Flow with the bundled public Client ID. No client secret is shipped, and no developer app setup is required.
- **Channel point listener** — EventSub over WebSocket (`channel.channel_points_custom_reward_redemption.add`), with reconnect/resubscribe handling and startup reconciliation.
- **EVE IGN gatecheck** — resolves Twitch names through RustyBot, EVE2Twitch, and optionally EVE2Stream, then validates the character through ESI. Exact EVE character names are validated directly with ESI. Names that cannot be resolved are refunded.
- **EVE portraits** — the resolved character's ESI portrait appears on the hit list and overlay, with corporation and alliance details.
- **Reward creation** — creates the redeem through Helix so the app owns it and can fulfill/refund its own redemptions.
- **Ranked weekly list** — one redeem = one vote; targets merge by EVE character ID, falling back to normalized IGN; first-added wins ties.
- **Alerts & sounds** — animated browser-source alerts, bundled voice lines for new targets, votes, new #1s, and the weekly winner, built-in synth fallback, uploaded MP3/OGG/WAV/M4A, per-event sounds, volume, duration, test buttons.
- **OBS overlay** — combined source, list-only source, and alerts-only source. Transparent 1920×1080 layout, seven themes, position/scale options, and a live draft preview with backdrop and safe-area guides.
- **First-run setup** — a guided checklist from Twitch connection to reward creation, EVE SSO, overlay style, OBS source, and a test alert.
- **EVE mail** — connect one or more EVE characters with SSO, then send the end-of-week **Hit Approved** decree from the selected character. CSPA charges block the winner mail instead of being paid.
- **Refunds** — invalid names, missing/inactive EVE IGNs, self-votes, blocked names, and per-viewer limit overruns are `CANCELED` and refunded automatically (for app-owned rewards).
- **Weekly reset** — **End week** locks the final list and stamps the overlay **Hit Approved** until you press **Start new week**, which archives the board and ledger and begins a clean week.
- **Exports** — current board CSV/JSON, full redemption ledger CSV, and a complete JSON export.
- **Chat** — broadcaster chat connection, new-target announcements, and `!hitlist` / `!hl` top-five replies.
- **Local data** — JSON store in the app data folder, OS-encrypted Twitch session in Electron, boot backups, no telemetry.

Chat is intentionally limited to the top-five command, new-target announcements, and IGN rejection notices for now. Moderation commands and cloud sync are not implemented.

---

## Requirements

- Windows 10/11 (the current build targets Windows; the server/UI can run cross-platform from source).
- Node.js 22+ for running from source.
- A Twitch **Affiliate or Partner** channel with Channel Points enabled.
- OBS Studio (or any browser-source-compatible compositor) on the same PC.

Channel Points do not exist for normal Twitch accounts. The app detects this and explains it, but it cannot create Channel Points for a non-affiliate.

---

## Quick start (from source)

```bash
npm install
npm run dev
```

- Dashboard: <http://127.0.0.1:5173>
- Local API: <http://127.0.0.1:5310>
- Overlay: the app prints the exact URL on the Overlay tab.

For the actual desktop window:

```bash
npm run build
npm start
```

`npm start` rebuilds and launches Electron. The dashboard loads from the app's local server, not a hosted site.

For live-reload UI plus the Electron shell:

```bash
npm run dev:desktop
```

### Scripts

| Script | What it does |
|---|---|
| `npm run dev` | Fastify API + Vite dashboard (browser workflow) |
| `npm run dev:desktop` | API + Vite + Electron window |
| `npm run build` | TypeScript server build + Vite UI build |
| `npm start` | Build and launch Electron |
| `npm run typecheck` | Typecheck server and UI |
| `npm run package` | Unsigned Windows NSIS installer + portable exe |
| `npm run package:signed` | Same, but allows certificate signing and icon editing when configured |

Output goes to `release/`:

- `SpongeyJon Hit List Setup 0.2.5.exe` — installer
- `SpongeyJon Hit List 0.2.5.exe` — portable build

The unsigned scripts package the unpacked app, stamp `build/icon.ico` into the app executable with `rcedit`, then build the installer and portable exe from that prepackaged app. This keeps the SpongeyJon icon on the exe even on Windows machines without symlink privileges (electron-builder's normal icon editor otherwise fails while extracting its signing tools). For a production release, add a code-signing certificate, run `package:signed`, and use a machine/Developer Mode setup that allows the signing tools to extract.

---

## First-run setup

After the first Twitch login, the app opens a **Setup** tab that walks through:

1. Twitch connection (automatic)
2. Creating the channel point reward
3. Connecting the EVE character used to send the end-of-week mail
4. Choosing the overlay theme, position, and scale
5. Copying the combined browser source into OBS
6. Sending a test alert

Progress is saved locally, so you can skip the guide and resume from the Setup tab or **Settings → Setup guide**. Existing installs are treated as complete; use **Restart guide** in Settings to walk through it again.

---

## Twitch application setup

The app ships with its own public Client ID. Client IDs are public by design; there is **no client secret anywhere in the app**.

Flow:

1. The app requests a device code from Twitch.
2. It opens `twitch.tv/activate` with the code prefilled.
3. The streamer approves the requested scopes.
4. The app stores the returned access/refresh tokens in the OS keychain (`safeStorage` in Electron).

Public-client refresh tokens are single-use and rotate on every refresh. They expire after 30 days of inactivity, so an install that has not been opened for a month asks the streamer to reconnect once. Active installs rotate silently.

### Scopes requested

| Scope | Purpose |
|---|---|
| `channel:read:redemptions` | Receive redemption events and read reward state |
| `channel:manage:redemptions` | Create/update the reward and fulfill/refund redemptions |
| `chat:read` | Read `!hitlist` commands |
| `chat:edit` | Post announcements and command replies |

Use the **broadcaster account** you stream from. A separate bot account cannot manage the broadcaster's rewards.

---

## The Twitch reward ownership rule

This is the most important Twitch API constraint for this app:

> Only the app that **created** a reward can fetch, fulfill, or refund its redemptions.

Rewards created manually in the Twitch dashboard are read-only to third-party apps. The app can still see live redemption events and update the list, but it cannot refund invalid names or mark them fulfilled.

Therefore:

- **Create the reward from the app.** The app creates it with `should_redemptions_skip_request_queue = false`, which leaves redemptions `UNFULFILLED` until the app accepts them (`FULFILLED`) or rejects them (`CANCELED` = points refunded).
- After creation, the reward can still be edited in the Twitch dashboard for visuals and limits; ownership stays with the app's Client ID.
- A dashboard-made reward selected in the app is shown as **read-only**. The overlay still works, but refunds/fulfillment must be handled in Twitch's reward queue.

If `skip request queue` is enabled on a reward, Twitch auto-fulfills it immediately and refunds are no longer possible. The app deliberately does not enable it.

---

## EVE mail setup

The app uses EVE SSO with **PKCE**; it does not ship or use an EVE client secret.

1. Register an EVE application at <https://developers.eveonline.com/>.
2. Set the callback URL to `http://127.0.0.1:5310/eve/callback`.
3. Enable the scopes:
   - `esi-mail.send_mail.v1`
   - `esi-characters.read_contacts.v1`
4. Put the **public Client ID** in the app config. Do not put the client secret in the app.
5. In the app, go to **Settings → EVE mail → Connect EVE character** and authorize the character that should send the mail.

The app must be running on port 5310 for the registered callback to work. Multiple EVE characters can be connected; one is selected as the default sender.

At the end of the week, the final dashboard has **Send winner mail**. It previews the sender, recipient, subject, body, and CSPA cost before sending. The recipient is the **#1 target** on the final list. If that target has a CSPA charge, the mail is **not sent**. Only one winner mail is sent per week.

By default the mail is sent **automatically when End week is pressed**. Turn that off in **Settings → EVE mail** to send manually; a failed automatic send still leaves the final list locked and the manual button available for retry.

---

## EVE Online / IGN gatecheck

When gatecheck is enabled, the redeem input can be either the **target's Twitch login** or an **exact EVE character name**. Twitch logins go through the IGN providers; exact EVE names are validated directly with ESI and do not need a Twitch binding.

### Lookup order

1. **RustyBot API** — `GET https://api.rustybot.co.uk/api/ign/lookup?platform=twitch&username=<login>` with `x-api-key`. This includes the RustyBot IGN store and its eve2twitch read-through.
2. **EVE2Twitch** — `GET https://api.eve2twitch.space/twitch/login/<lowercase-login>`. Public, no key.
3. **EVE2Stream** — optional `GET https://api.eve2stream.space/accounts/twitch/by-login/<login>` with a bearer `e2s_...` token. Adds the `certified` flag.

If the input is not a Twitch-shaped name, or no Twitch binding is found, the app treats it as an exact EVE character name:

```text
POST https://esi.evetech.net/latest/universe/ids/
GET  https://esi.evetech.net/latest/characters/<eve_id>/
```

Direct EVE names are matched exactly (case-insensitive) and then reverse-checked against EVE2Twitch to attach a Twitch handle when one exists. A direct EVE target without a Twitch binding is still valid.

The first provider that returns a binding is validated through **ESI**:

```text
GET https://esi.evetech.net/latest/characters/<eve_id>/
```

The app stores the canonical IGN, corporation, alliance, character ID, and portrait. Portraits are cached under `portraits/` in the data folder and served at `/portraits/<character_id>.jpg`.

### Configuration

Open **Settings → EVE / IGN gatecheck**.

- **RustyBot API key** — paste the `IGN_API_KEY` from your RustyBot API `.env`. It is stored with the OS-encrypted secret store, never returned to the browser, and never exported. You can also set `RUSTYBOT_IGN_API_KEY` in the environment for a private build.
- **EVE2Stream token** — optional `e2s_...` token if you want the certified flag.
- **Require EVE SSO certified** — optional. When enabled, only EVE2Stream-certified Twitch bindings pass. Direct EVE character names cannot be certified, so they are rejected in this mode. This requires an EVE2Stream token.
- **Announce failed checks in chat** — mentions the redeemer and tells them to pick another person.

If no RustyBot key is configured, the app falls back to the public EVE2Twitch lookup. EVE2Stream is always optional.

### Failure behavior

- A missing/invalid name, a Twitch name without an IGN, an EVE name that ESI cannot resolve exactly, or an ambiguous Twitch lookup is rejected.
- The redemption is `CANCELED`, so channel points are returned.
- The overlay shows a refunded or rejected alert, and chat (when connected) mentions the redeemer with “pick another person”. Twitch's own reward queue only shows `CANCELED`; it cannot carry a custom rejection reason.
- If the lookup service is unavailable, the app retries once and then refunds instead of accepting an unverified name.
- **Refunds require an app-owned reward.** If the selected reward was created in the Twitch dashboard, Twitch will not let the app cancel it. Create the reward from the Reward tab if failed IGN checks must not take points.

“Active IGN” here means the binding exists and ESI returns a live character record. Public ESI cannot tell whether the character is currently logged in; that would require the character's own EVE SSO token.

---

## OBS setup

Open the **Overlay** tab in the app. Three browser-source URLs are provided:

| Source | Use |
|---|---|
| **Combined** | List + alerts in one source |
| **List only** | Board only; silent, so it can sit under a webcam |
| **Alerts only** | Alert banners only; list hidden |

Steps:

1. OBS → **Add → Browser**.
2. Paste the URL. Set width `1920`, height `1080`.
3. Leave **Shutdown source when not visible** off so alerts are not missed.
4. Leave **Refresh browser when scene becomes active** off; the overlay reconnects and re-syncs itself.
5. If your OBS version supports **Control audio via OBS**, enable it and route the source to its own audio track.

The overlay is transparent and responsive to the app's settings. It re-renders the list from a server-sent event stream and shows a queue of alerts so simultaneous redemptions do not overlap.

![Hit List overlay alert](docs/overlay-alert.png)

Alert banners for new targets, point updates, new #1 targets, and the weekly winner include the commander artwork. Refunded and test alerts stay text-only.

### Sounds

The **Overlay → Alerts & sounds** section lets you assign an uploaded file to:

- new target
- vote on an existing target
- new #1 target

If no file is assigned, the overlay uses a built-in WebAudio synth. Uploads are stored in the local data folder and served from `/sounds/`. If a referenced file is deleted, the overlay falls back to the synth.

Four bundled voice lines ship with the app and are selected by default: **A new target.mp3**, **Votes Updated.mp3**, **New number one.mp3**, and **week ending.mp3**. They live in the project `Sounds/` folder (with `public/voice/` as the packaged fallback) and are copied into the app data `sounds/` folder on first launch, so they appear in the pickers and can be replaced with any upload. **Delete all local data** removes custom uploads but restores these four bundled defaults. The alert banner stays up until its clip finishes (up to 30 seconds), which keeps longer announcements from overlapping. The week-ending clip plays when you press **End week**, with the #1 target crowned in the banner.

> Browsers may block autoplay until the page has been interacted with. OBS browser sources normally allow audio; in a normal browser tab, click the overlay once to unlock WebAudio.

---

## Using the app

1. **Connect** the broadcaster account.
2. Open **Reward** and create `Add to the Hit List` (or your preferred title/cost/prompt). Text input is required by design; the default prompt asks for the target's Twitch name or exact EVE character name.
3. Configure the IGN gatecheck in **Settings → EVE / IGN gatecheck** if you want RustyBot coverage or EVE2Stream certification. The public EVE2Twitch fallback works without a key.
4. Optionally tune per-viewer/per-stream limits and cooldown. The app also enforces its own per-viewer weekly limit and name rules.
5. Open **Overlay** and copy the combined URL into OBS.
6. Redeem the reward once yourself, or use **Dashboard → Simulate a redeem**, with a real Twitch handle or exact EVE character name, to confirm the full pipeline.
7. **End week** locks the current final list, stamps the overlay **Hit Approved**, and announces the #1 winner. The list stays final until you press **Start new week**, which archives the board/ledger and resets the overlay.
8. Export or delete data from **Settings → Data & exports**.

### Chat

The app joins the broadcaster's chat with the same account:

- `!hitlist` or `!hl` → prints the top five targets.
- New accepted targets are announced when **Announce new targets in chat** is enabled.
- Failed IGN checks mention the redeemer and tell them to pick another person when **Announce failed checks in chat** is enabled.
- Outgoing chat is queued at one message per 1.6 seconds to stay inside Twitch rate limits.

Chat status is shown in the sidebar and in **Settings → Chat connection**.

---

## Data & privacy

In Electron, the data folder is:

```
%APPDATA%\SpongeyJon Hit List\
```

When running from source with `npm run dev`, it is `./data/` in the project.

| File | Contents |
|---|---|
| `settings.json` | Overlay, alerts, list rules, reward config, IGN gatecheck rules |
| `week.json` | Current week and ranked targets |
| `redemptions.json` | Redemption ledger (deduped by redemption ID) |
| `auth.json` | Twitch session; OS-encrypted in Electron, plaintext in dev-only mode |
| `secrets.json` | Optional RustyBot API key and EVE2Stream token; OS-encrypted in Electron |
| `sounds/` | Uploaded alert sounds |
| `portraits/` | Cached EVE character portraits served to the overlay |
| `archive/<week-id>/` | Ended-week board, ledger, and summary |
| `backups/` | Boot-time snapshots (newest 20 retained) |
| `app.log` | Local diagnostic log |

Exports:

- Current board — CSV or JSON
- Redemption ledger — CSV or JSON
- Everything — JSON (board + ledger + settings; overlay key excluded)

**Delete all local data** in Settings disconnects Twitch and wipes the board, logs, archives, sounds, cached portraits, EVE SSO tokens, integration secrets, and settings. It also deletes the app-created Twitch reward when the app still has its ID and is connected; if the reward was created outside the app, it must be removed from the Twitch dashboard.

The app sends no analytics or telemetry. It talks to Twitch's OAuth/Helix/EventSub endpoints, the IGN providers you enable (RustyBot / EVE2Twitch / EVE2Stream), and EVE's ESI and image servers. If you configure RustyBot, the target's Twitch login is sent to your RustyBot API; the resolved character ID is sent to ESI. Direct EVE names are sent to ESI and may be reverse-checked against EVE2Twitch for a Twitch handle. Everything else stays on this PC.

---

## Architecture

```
Twitch
  ├─ OAuth device flow ─────────────┐
  ├─ Helix (REST) ─────────────────┤
  ├─ EventSub (WebSocket) ─────────┤
  └─ chat (IRC over WebSocket) ────┤
                                   │
EVE                                │
  ├─ RustyBot / EVE2Twitch / EVE2Stream (Twitch -> IGN)
  └─ ESI + images.evetech.net (character, corp, portrait)
                                   ▼
                         Electron main process
                         ├─ TwitchAuth + safeStorage
                         ├─ TwitchApi
                         ├─ EventSubClient
                         ├─ ChatClient
                         ├─ IgnResolver + EsiClient + portrait cache
                         ├─ HitListService + JSON store
                         └─ Fastify 127.0.0.1:5310
                              ├─ /            dashboard (Vite/React)
                              ├─ /overlay     OBS browser source
                              ├─ /sounds      uploaded alerts
                              ├─ /portraits   cached EVE portraits
                              └─ /api/live    SSE state/alerts
```

- **No public webhook endpoint** is required. EventSub's WebSocket transport is used specifically so a local app can receive events without hosting.
- The dashboard and overlay are separate consumers of the same SSE stream.
- Redemption handling is idempotent: the ledger is keyed by Twitch redemption ID, so EventSub redeliveries and startup reconciliation cannot double-vote.
- On launch the app reconciles unfulfilled redemptions for app-owned rewards and retries failed status updates with backoff.
- The overlay only trusts a per-install overlay key; the server binds to `127.0.0.1`, and mutating requests are origin-checked.

### Source layout

```
electron/main.cjs          Desktop shell and safeStorage bridge
build/icon.ico             SpongeyJon Windows icon
src/ui/assets/             SpongeyJon mark and full logo
public/overlay/logo-mark.png  Overlay brand mark
src/server/
  index.ts                 Fastify bootstrap, routes, SSE, services
  config.ts                Ports, managed client ID, scopes, paths
  store.ts                 JSON persistence, settings normalization, week archive
  secureStore.ts           OS-encrypted Twitch token envelope
  secrets.ts               OS-encrypted integration credentials
  auth.ts                  Device flow, refresh rotation, status
  esi.ts                   Public ESI character/corp/alliance client
  ignResolver.ts           Twitch -> IGN provider chain and ESI validation
  portraits.ts             Local ESI portrait cache
  twitchApi.ts             Helix client (rewards, redemptions, EventSub)
  eventsub.ts              WebSocket session, reconnect, resubscribe
  hitlist.ts               IGN gatecheck, voting, refunds, alerts, reconciliation
  chat.ts                  IRC WebSocket, !hitlist, announcements, queue
  export.ts                CSV/JSON exports
  public/overlay/          Hand-written transparent overlay (HTML/CSS/JS)
  src/ui/                  React dashboard
```

---

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Login says the app type is wrong / token exchange fails | Reconnect Twitch. If it still fails, check the app log and the managed Twitch app configuration. |
| EventSub status is error | Reconnect Twitch so the redemptions scopes are granted. |
| Reward is read-only | It was created in the Twitch dashboard or by another app. Create a new reward from the Reward tab. |
| Redemption sits `PENDING` | The reward is not app-owned, or Twitch rejected the status update. Check the Twitch reward queue. |
| No alert sound in OBS | Use **Control audio via OBS**, check the source volume, and make sure the source is not set to shut down when hidden. |
| Overlay is blank | Verify the URL includes the current `?key=`; keys change after **Delete all local data**. |
| Port 5310 is busy | The server tries 5310–5321 and reports the actual port in the app. OBS URLs always reflect the active port. |
| Installer build fails with `Cannot create symbolic link` | Use `npm run package` (unsigned) on a non-admin machine, or enable Windows Developer Mode / run as admin for the signed build. |
| SmartScreen warning | Expected for an unsigned build. Add a code-signing certificate before distributing. |

---

## Twitch compliance notes

This is a private, local-first tool for one channel. You remain responsible for complying with Twitch's terms.

- **Ship the public Client ID, never a client secret.** Twitch's app registration docs are explicit that client IDs are public and secrets must remain confidential.
- Do not sell, transfer, or sub-license the Twitch app ID. If the channel changes hands, re-authorize with an app you control.
- The Twitch Developer Services Agreement prohibits selling/monetizing Twitch Data, using it for off-Twitch marketing, and exceeding rate limits. This app is local-first and does not aggregate or resell viewer data.
- Keep retention user-controlled. The app has weekly archives, exports, boot backups, and a full local delete.
- Channel Points require Affiliate/Partner status.
- Avoid using Twitch marks in the product name or implying endorsement. "for Twitch" descriptively is the usual pattern; follow Twitch's current brand guidelines.
- Twitch can revoke the Client ID or app access at any time. If that happens, the app needs a replacement build with a new public Client ID.
- "Hit List" plus real usernames can read as targeting people. Keep the feature framed as in-game/entertainment, provide the name blocklist, and consider a softer public name.

This is not legal advice. Have a lawyer review the Twitch Developer Services Agreement, your EULA, and privacy policy before launch.

---

## Known limitations

- Windows build is the tested target. The Node server and web UI can run elsewhere from source, but OBS/local-port expectations are Windows-first.
- No auto-updater. Sell/distribute new builds manually or add an update service later.
- One broadcaster per running instance.
- JSON store instead of SQLite. It is fast enough for this workload and avoids native module rebuilds; a SQLite adapter can replace the store layer later.
- The Twitch login uses a Public app + Device Code Flow only. Confidential apps (which require shipping or brokering a secret) are not supported.
- Chat supports `!hitlist`/`!hl`, new-target announcements, and IGN rejection notices. Moderation commands are future work.
- IGN gatecheck depends on RustyBot/EVE2Twitch/EVE2Stream availability. If all providers are down, the app retries once and then refunds instead of accepting an unverified name.
- Public ESI proves the character exists, not that it is currently online or subscribed. Verifying live online status would require that character's own EVE SSO token.
- Full RustyBot IGN coverage needs an `IGN_API_KEY`. Without it, only EVE2Twitch's public bindings are used.
- Direct EVE character names are validated by ESI, but a Twitch handle is only attached when EVE2Twitch has a reverse registration for that character.
- If a single-word EVE name is also a valid Twitch login, the Twitch binding takes priority. Use an unambiguous exact EVE name when both exist.
- Certified mode rejects direct EVE names; certification requires a Twitch binding.
- Code signing is not configured. The SpongeyJon mark is included in the app UI, overlay, executable icon, installer, and portable exe; the unsigned build will still trigger a Windows SmartScreen warning.

---

## License

Private / unlicensed. Add your own commercial license before distribution.
