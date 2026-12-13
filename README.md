# Voncloft-Kasts

A self-hosted podcast library, web player, and sync server for Kasts on Linux and AntennaPod on Android. Keep your subscriptions, listening progress, and ordered queue together while using your own LAMP server.

The website is called **Podcast Sync**. Open `/dashboard/` on your server and sign in with the same sync account used by your apps. An HTTP-only session cookie keeps you signed in across page refreshes; your password is not stored in browser storage. Sign out ends the server session.

## What the website does

- **Overview:** shows subscription, queue, device, and playback-update totals, plus your queue and recent listening activity. Click each of the four summary cards to open its matching page.
- **Subscriptions:** displays podcast artwork and names. Click a podcast or episode title/thumbnail to read the full synopsis, browse episodes, play audio, or add episodes to the shared queue. Subscribe by RSS URL or remove subscriptions.
- **Library search:** searches podcast names and episode titles across subscribed podcasts and the shared queue. Matching episodes include their podcast name, Play, and Add to queue controls. Titles are indexed while feeds load, so you do not have to open every podcast first. Inside a podcast, filtering also searches episode synopses; a labeled matching excerpt explains synopsis-only results. Click a result to read its full synopsis with matching text highlighted.
- **Discover:** searches Apple Podcasts by show name, topic, or creator. Click a thumbnail or title to preview a podcast and its episodes without subscribing. Subscribe remains a separate choice on both the search card and the podcast page.
- **Back navigation:** the on-page Back button with an arrow icon and browser Back return to the saved results, query, filter, visible item count, and scroll position. Browser Forward reopens the podcast.
- **Web playback:** streams audio from the publisher, saves listening progress, supports playback speed and skip controls, and can continue through the selected listening list. Finishing an episode on the website removes it from the shared queue if it is queued.
- **Shared queue:** add, remove, clear, and reorder episodes. Drag the grip beside a queue row to move it freely with a mouse or touch. Earlier/Later buttons and keyboard Up/Down/Home/End are also available. Reordering filtered results preserves hidden episodes. The stored queue and order are exchanged with the modified desktop and Android clients.
- **Sorting and counts:** sort subscriptions by latest episode date in either direction, title, or count. Thumbnail counts can show Unplayed, Played, Total episodes, In queue, or Off. Episode lists also support newest/oldest ordering.
- **Devices:** shows registered sync identities and separate last-reported playback snapshots, including episode, playing/paused/stopped state, and position. Open Devices or use Refresh for new reports.
- **Playback history:** shows the latest synced episode-state records. These are not a complete listening-session history or a lifetime listening-time total.
- **Android download:** the sidebar has a Latest Android APK link with the available custom app version. It downloads from the server's public downloads folder without signing in.

- **Account settings:** click your username beside Sign out to change your sync password. Enter the current password and the new password twice (at least 12 characters, at most 72 UTF-8 bytes). This browser stays signed in; older sessions end. Update Kasts and AntennaPod with the new password. The database password is separate.

## Versions covered by this update

| Component | Version |
| --- | --- |
| Website and server update | **1.1.10** |
| AntennaPod Queue Sync | **3.12.3-vonqueue.7** / Android versionCode **3120401** |
| Kasts with action-triggered queue sync | **26.08.3, package release 8** |

The features above describe the 1.1.10 update package. Older archives committed to this repository may contain earlier versions; check the website footer or `/health` on your installed server. Updating this README alone does not deploy the application.

## How synchronization works

Use one account on the website, Kasts, and AntennaPod Queue Sync. Distinct device names make the clients easier to identify. Sharing a sync identity is possible, but the Devices page then lists that identity once; playback reports still identify separate players.

Website changes save immediately. **Kasts release 8 and AntennaPod revision 7 sync on actions, with no idle polling**. Adding/removing subscriptions, adding/removing/clearing/reordering/sorting the shared queue, changing played/unplayed state, playing, pausing, seeking and finishing episodes trigger sync. Kasts batches events for about 2 seconds and Android for about 3 seconds. Changes made during a sync get a follow-up, and an acknowledgement preserves later pending edits.

Opening/signing into an app and explicit refresh/manual sync also load changes. A device sitting idle makes no periodic sync requests. Periodic RSS feed refreshes do not trigger account sync; routine playback position checkpoints remain local until a playback action sends them. Android revision 5 cancels the old periodic sync job created by revision 4. Pending failed action saves may retry, subject to network/battery restrictions, but successful sync does not schedule more work.

**An idle device receives another device's changes on its next action, opening or manual sync.** There is no incoming polling or server push. The website reloads data on opening/returning, refresh and completed library/playback actions. Update all clients and refresh existing browser tabs to stop the old timers.

The Devices page shows **last reported playback**, sent on playback events. There are no recurring presence heartbeats or Devices-page polls. A reported playing/paused state is a snapshot, not proof that the device is currently playing or online. Playback state does not remotely start or pause another device. Downloaded audio files and local settings such as volume or view sorting are not shared.

Queue membership and order require the modified clients because ordinary gpodder sync does not carry an ordered queue. Stock clients can use compatible subscription and episode-state endpoints, but do not gain queue sync or playback reporting just by changing the server address.

Played/unplayed counts and title searches use episodes still listed in the publisher's feed, up to the parser limit of 2,000 episodes per feed. Old episodes already in the shared queue remain searchable there. Failed feeds are indicated in search results. Sorting preferences for subscription and episode views are local; changes to the actual shared queue order sync between devices.

## Server requirements and initial setup

- Apache 2.4 with URL rewriting and your PHP handler, including PHP-FPM if used.
- PHP 8.1 or newer with PDO, the selected database driver, sessions, JSON, and DOM/XML.
- MariaDB/MySQL for a LAMP deployment; SQLite is also supported by the server.
- Publisher-feed downloads through PHP HTTPS support, or the system `curl` command with HTTPS support and PHP `proc_open` enabled.
- A writable private `server/var/` directory for runtime caches and sessions.

No Nextcloud, Docker, Composer, Android Studio, or cron job is required to use the delivered server and APK. See [the initial setup guide](docs/SETUP.txt) and [client build instructions](docs/BUILD.txt) for the base installation; use the component versions above for the newer queue/playback-report features.

Point Apache's DocumentRoot at **`server/public/`**, not the repository root. Keep database credentials in `server/config/config.php`, outside the public directory. Initialize the database and create the sync user with `server/bin/manage.php` as described in the setup guide. Use that sync username/password in each client; the database password is separate.

Your website can use HTTP on your LAN. Publishers may still require HTTPS for feeds and artwork, which the server fetches using PHP or curl. HTTP does not encrypt the sync credentials; use HTTPS when exposing authenticated access outside your trusted LAN.

## Updating the existing LAMP installation

Use the supplied **`Podcast-Sync-Web-Player-1.1.10.zip`** update package. On the LAMP server, after copying it into `/tmp`:

```bash
(
set -e
unzip -o /tmp/Podcast-Sync-Web-Player-1.1.10.zip -d /tmp/podcast-web-player-1.1.10
bash /tmp/podcast-web-player-1.1.10/install.sh /media/Websites/kasts_server/server
curl -fsS http://127.0.0.1:87/health
)
```

Substitute your own installation path and server address when deploying elsewhere. The installer's default target is `/media/Websites/kasts_server/server`.

The installer verifies checksums and PHP requirements, backs up the previous application files and README, publishes the Android APK, and prints a rollback command. It does not replace the configuration or database and does not require a database migration. The repository README is installed one directory above `server/`.

Open `http://YOUR-SERVER/dashboard/` and use **Ctrl+Shift+R** once. The footer and `/health` should report **1.1.10**. Refreshes restore your session and current page. If upgrading from before 1.1.6, sign in once to renew the session. If PHP-FPM has an opcode cache with timestamp checks disabled, reload PHP-FPM so it reads the updated PHP files.

## Android app and public download folder

The sidebar's **Latest Android APK** link points to:

```text
/downloads/AntennaPod-Queue-Sync-3.12.3-7.apk
```

The installer places the file at:

```text
server/public/downloads/AntennaPod-Queue-Sync-3.12.3-7.apk
```

That is an intentionally public static download; only the app package belongs there. Source archives, configuration, backups, and the update ZIP remain outside the web document root.

Open the sidebar link on your phone and install over the existing **AntennaPod Queue Sync** app. Keep the app installed so Android retains its library and settings. Revision 7 uses the same signing certificate as earlier custom revisions. Android Studio is not needed; Android 6.0 or newer is required.

The custom package is `de.danoeh.antennapod.vonqueue`; it is separate from stock AntennaPod. This is a signed custom debug build, not an upstream Play Store release. Future custom updates must retain the same signing key. The update ZIP includes the corresponding AntennaPod source, patch, build instructions, and GPL license.

The app provides explicit **Newest first / Oldest first** controls on subscriptions, podcast episode lists, and the queue. Subscription order compares each show's latest episode date. Queue sorting changes the shared queue order automatically.

## Updating Kasts on the desktop

The companion `kasts/` directory includes the release 8 Scratch recipe and all eight patches. The workstation recipe has already been updated. Build/install it on the desktop, then completely quit and reopen Kasts:

```bash
sudo scratch install kasts -r -n
```

Release 8 includes the earlier A–Z/Z–A thumbnail-count fix and automatic synchronization on actions. The package source builds successfully; it is not installed by the server installer.

## Android synchronization status

Revision 6 corrects the misleading **Failed 12/31/1969 7 PM** display when the saved attempt timestamp is zero. That date does not mean the phone or server clock is wrong. The screen now distinguishes no recorded attempt, a queued job, a running job, and waiting for a network or unmetered connection. Job observation is local and does not poll the server.

**Synchronize now** replaces a waiting retry job with a fresh immediate request, while respecting the existing network setting and retaining a running sync. **Force full synchronization** resets server cursors when the worker starts, preserving the last actual attempt date and pending changes. It does not reset your library or queue.

If it says **Waiting for an unmetered connection**, check Android's Wi-Fi metered setting and AntennaPod's synchronization data-use preference. VPNs can affect routing or Android's network classification; a LAN server must be reachable from the phone. This release fixes the demonstrated status/retry bugs; the specific cause of an unstarted job on a physical phone still requires checking the new status or device logs.

## Playback upload compatibility

Revision 7 fixes saved playback actions losing their timing fields when the position or duration is zero. This could turn a valid action into `-1` values and repeatedly fail `POST /api/2/episodes/...` with **Invalid playback position**. Server 1.1.10 accepts the legacy `-1` unknown sentinel: a known position is retained, unknown start/duration becomes zero, and a record with an unknown position is acknowledged without overwriting existing progress. Already-lost timing cannot be reconstructed from an unknown record; valid pending actions continue to upload. Other invalid values remain rejected.

Install both the server update and APK revision 7, then tap **Synchronize now** once. Initial refresh waits only for subscribed remote podcasts eligible for refresh, so cached previews and local feeds cannot hold it open. When a retry is queued after failure, the synchronization screen retains the last error, including the HTTP method, endpoint and server explanation when available. Successful sync clears it. No idle polling was added.

## Connecting the clients

In **Kasts**, choose Settings → Synchronization → gpodder.net → Log In, enable the custom server option, and enter the server's base URL and sync account. Use the base URL, without `/dashboard/` or `/api/2`. The gpodder.net choice also supports a self-hosted compatible server; the Nextcloud option uses a different protocol.

In **AntennaPod Queue Sync**, choose the gpodder.net synchronization provider, enter the same custom server base URL, and use the same sync account. Select or create a device identity, then synchronize. Install the modified Kasts/AntennaPod versions for shared queue support and action-triggered playback reports.

## Changelog

### Website 1.1.10 and AntennaPod 3.12.3-vonqueue.7 — 2026-11-24

- Preserve zero playback positions and unknown durations through Android action storage and upload.
- Accept legacy unknown timing fields on the server while protecting previously saved progress.
- Exclude cached previews, archived/local podcasts and disabled feeds from initial-refresh gating.
- Keep the last concrete synchronization error visible while retry work is queued.
- Publish APK revision 7 in the sidebar; retain the signing identity and Kasts release 8.



### Website 1.1.9 and AntennaPod 3.12.3-vonqueue.6 — 2026-11-24

- Fix the bogus 1969 failure shown for a missing sync timestamp.
- Display queued, running and network-waiting job state without server polling.
- Let manual synchronization restart waiting/backoff work, preserving running work and pending edits.
- Defer full-sync cursor reset until work starts and preserve the last actual attempt date.
- Store success/failure before notifying the screen so it reads the current outcome.
- Publish APK revision 6 in the website sidebar. Kasts remains release 8; no desktop rebuild is needed for this update.


### Website 1.1.8, AntennaPod 3.12.3-vonqueue.5 and Kasts release 8

- Correct synchronization to run on actions rather than idle polling.
- Remove foreground/background periodic account sync, periodic playback uploads and presence heartbeats.
- Cancel Android revision 4's already-scheduled periodic sync job when upgrading.
- Periodic RSS refreshes no longer trigger account sync; manual refresh still does.
- Preserve automatic sync on queue edits, subscriptions, play/pause/seek/completion and played-state changes, with retries for pending failed actions.
- Devices displays last-reported playback rather than implying continuously live status.
- Idle devices receive remote changes on their next action, opening or manual sync. Update every client to remove the previous timers.


### Website 1.1.7, AntennaPod 3.12.3-vonqueue.4 and Kasts release 7

- Automatic outgoing sync for subscriptions, all queue edits and shared playback changes.
- Incoming checks about every 30 seconds while the apps are open; Android also schedules background work and checks during playback.
- Queue-only Android edits now schedule synchronization, including drag moves and newest/oldest sorting.
- Kasts quick sync now schedules a full bidirectional library exchange, including the shared queue.
- Preserve changes made during an upload, coalesce pending jobs, suppress remote queue feedback, and retry failures.
- Website sidebar publishes APK revision 4, using the existing signing certificate; no database migration.
- Kasts release 6 count fix is included: alphabetical subscription sorting keeps the unread badge.


### Website 1.1.6

- Click the signed-in username to open Account settings and change the sync password.
- Requires the current password, matching new passwords and a session token; rotates the current session and invalidates older sessions.
- Queue rows support dragging by their grip, edge scrolling and keyboard Up/Down/Home/End. Earlier/Later controls remain available.
- Queue moves save through the existing revision-aware shared queue and preserve episodes hidden by filters.
- No database migration or new Android build is required. Update the saved sync password in each app after changing it.


### Website 1.1.5

- Click episode titles or thumbnails to open full synopsis details.
- Podcast synopses are expanded; search terms are highlighted and synopsis-only matches show an excerpt.
- A Back button with an arrow icon works throughout the website and restores the prior search context.
- Refresh restores the signed-in session and current page without storing a password in browser storage.
- The four Overview summary cards link to Subscriptions, Queue, Devices and Playback history.


### Website 1.1.4

- Discover thumbnails and titles open podcast previews without subscribing.
- Subscribe remains available on both Discover cards and podcast details.
- Browser Back/Forward and Back to search results preserve navigation context.
- Library search also matches episode titles and exposes playback/queue actions.
- The sidebar shows the latest custom Android APK version and public download.
- README now explains the website, setup, sync behavior, downloads, and limits.

### AntennaPod 3.12.3-vonqueue.3

- Explicit newest/oldest choices for subscriptions, podcast episodes, and queue.
- More visible sorting controls; existing queue sync and live reports retained.

### Website 1.1.3

- Configurable subscription counts and live player status on the Devices page.

### Website 1.1.2

- Continuous playback fixes, date ordering, and artwork handling for larger feeds.

### Earlier releases

- Initial gpodder-compatible server, ordered queue sync, dashboard, and web player.
- Publisher downloads through system curl when PHP HTTPS support is unavailable.

### Website 1.1.11, AntennaPod 3.12.3-vonqueue.8, Kasts 26.12.0 release 11 — 2026-12-13

New episodes now synchronize between Kasts and AntennaPod's Inbox through the shared server. Initial reconciliation merges existing New flags from both clients; it does not mark the whole unplayed archive as New. Subsequent New additions and dismissals propagate in both directions, with revisions preventing an older snapshot from resurrecting a dismissed episode. Played episodes and playback positions are preserved.

Install this server update, upgrade Kasts using its updated Scratch recipe, and install AntennaPod Queue Sync 3.12.3-vonqueue.8 over the existing app. Open/sync Kasts, then synchronize the phone; sync Kasts once more to receive flags contributed by the phone. The supplied phone database backup is not imported or modified.

Synchronization stays action-driven. Changes are uploaded after user actions, and another device receives them when opened, refreshed, or otherwise synchronized. An idle device does not poll.

The installer adds the `ps_inbox` table without replacing existing accounts, subscriptions, queues, or episode actions. Original application files and README are backed up with a rollback script. The APK link in the website sidebar now points to `/downloads/AntennaPod-Queue-Sync-3.12.3-8.apk`.

### Website 1.1.13, AntennaPod 3.12.3-vonqueue.9, Kasts 26.12.0 release 12 — 2026-12-13

- Receive changes from other devices automatically: a small authenticated account revision check runs every five seconds while connected. Actual library synchronization runs when the revision changes; unchanged checks do not upload or replay the library.
- Keep the website Inbox, queue, subscriptions and playback records current without pressing Refresh. Inbox supports artwork, details, search, newest/oldest sorting, playback, add-to-queue and dismiss controls.
- Add an Android foreground connection service with visible connection/retry status, startup/reboot recovery, and a released-on-stop wake lock. Synchronization settings link to battery optimization controls for screen-off operation. This persistent connection uses additional battery; exempt AntennaPod Queue Sync from battery optimization and Samsung sleeping-app restrictions.
- Upload newly discovered Inbox episodes after automatic feed refreshes. Kasts listens for newly fetched entries; Android compares Inbox membership before and after refresh.
- Acknowledge only a successfully applied revision captured before synchronization. Changes received during synchronization remain pending. Failed attempts retry; no account shares another account's revision acknowledgement.
- Add the ps_changes table without replacing accounts or library data. Repeated identical writes and rolled-back writes do not advance the revision. Subscription and playback cursors describe their database snapshot, preventing slow operations from skipping records.
- Publish APK revision 9 in public/downloads and include its complete source, build instructions, original-signature APK and Kasts release-12 Scratch recipe with all nine patches.

Install this server update, rebuild/install Kasts release 12 and fully restart it, and install APK revision 9 over the existing phone app. Open the phone app once and enable unrestricted background use through Settings > Synchronization > Keep receiving with the screen off. Connected running clients receive subsequent remote changes automatically. A powered-off, force-stopped, suspended or unreachable device cannot synchronize until it runs and reconnects. Sort/filter preferences and downloaded audio files remain local.
