# ESP32-S3 Server Pinger

A small always-on watchdog for a home server and a handful of public sites.
Every minute it pings the LAN server, checks each site over HTTPS, and reports
anything that changes to Telegram. It also remembers what happened while it was
offline, so a power cut or an internet outage is reported *after* the fact with
a real start time and duration rather than just going quiet.

An RGB LED on the board shows the current state at a glance.

## What it watches

| Target | How | Alert |
|---|---|---|
| LAN server | ICMP ping, 3 strikes | Down / recovered, with downtime |
| Public sites | HTTPS request per cycle, 3 strikes | Down / recovered, with HTTP code and latency |
| Internet | Ping `1.1.1.1` and `8.8.8.8` | Outage start, duration, recovery |
| WiFi | Association state | Folded into the internet outage report |
| Mains power | NVS heartbeat + reset reason | Reported on the next boot |
| The server's `service-health-monitor` | Its heartbeat file over LAN HTTP, 2 strikes | Down / up, and "server alerts blocked" when it cannot send |

## Alerts it sends

- **Site down / up** — URL, when it first failed, when that was confirmed, how
  long it was down, and the HTTP status or connection error.
- **Internet restored** — when it went down, when it came back, total offline
  time, and what the failure looked like.
- **Power outage** — last time the board was alive, when power returned, and
  roughly how long it was dark.
- **Boot report** — reset reason, boot count, and what it is now watching.
- **Daily digest** at 09:00 — uptime, outage count, per-site availability.
- **Failover on / off** — when the iMac takes over port 443 from the server
  (and when it hands it back). The iMac reports it; see below.
- **Health monitor down / up** — the server's own service monitor stopped,
  hung, or its heartbeat page does not answer; and when it is back.
- **Server alerts blocked / flowing again** — the monitor runs, but has not
  been able to send through the server's Telegram bot for 15 minutes.
- **Server rebooting / shutting down, server back** — the server announces a
  planned reboot or shutdown, and the alerts about it are muted meanwhile. See
  "Planned reboot or shutdown" below.

Alerts raised while the connection is down are queued (up to 12) and sent once
it comes back, so an outage never swallows its own notification.

## Hardware

- ESP32-S3 dev board, **8MB flash**, with an addressable RGB LED on GPIO 48
- USB is a CH343 UART bridge, so serial is UART0 and *USB CDC On Boot stays off*
- Static IP `192.168.1.220`

## Repository layout

```
.
├── platformio.ini          board, partitions, libraries, OTA target
├── ota.sh                  build + flash over WiFi
├── README.md
└── src/
    ├── main.cpp            the firmware
    ├── sites.h             >>> the list of sites to check <<<
    ├── secrets.example.h   template (also HOMEKIT_SETUP_CODE)
    └── secrets.h           your credentials (gitignored)
```

## Getting started

This is a **PlatformIO** project. Arduino IDE and arduino-cli are not used and
are not required. Install the *PlatformIO IDE* extension in VS Code, open this
folder, and it will pick everything up.

**1. Credentials**

```bash
cp src/secrets.example.h src/secrets.h
```

Then fill in your bot token, chat ID and WiFi details. `secrets.h` is
gitignored; keep it that way.

**2. Sites to monitor**

Edit `src/sites.h`. One line per site, no other file needs changing:

```c
SITE("moodle.sy19.org", "https://moodle.sy19.org/")
SITE("dllmch.org",      "https://dllmch.org/")
```

A site counts as **up** on any HTTP status below 500, so 200, 301, 401 and 403
all mean "the server answered". 502/503/504, a refused connection, a DNS
failure or a TLS error mean **down**. If a site normally sits behind auth and
returns 401, that still counts as up — point the URL at a health endpoint if
you need something stricter.

**3. Network**

The static IP, gateway and the LAN server address are near the top of
`src/main.cpp`. The timezone is a POSIX TZ string, `HKT-8` by default.

## Building and flashing

**Over USB** (required the first time — OTA cannot bootstrap itself):

```bash
pio run -e usb -t upload            # or the VS Code PlatformIO buttons
pio device monitor                  # 115200 baud
```

**Over WiFi**, every time after that:

```bash
./ota.sh                 # or ./ota.sh <ip>
```

You will know it worked without watching serial: the board reboots and sends a
Telegram `PINGER ONLINE` with reset reason `software restart`. A failed or
interrupted OTA cannot brick it — the bootloader just keeps running the old
slot.

### If OTA hangs at 0% on macOS

This one is worth knowing about, because the symptom points at the wrong place.

OTA is a *callback* protocol. Your Mac sends a UDP invitation to the board on
port 3232 saying "connect back to me on port N", and the ESP32 then opens an
**inbound** TCP connection to your Mac to pull the firmware. That inbound
connection is judged by the macOS Application Firewall, and for an interpreter
it does not recognise — PlatformIO's bundled Python, miniconda, a venv — macOS
completes the TCP handshake and then immediately closes the socket before the
uploader's `accept()` ever returns.

The board therefore receives nothing and fails with:

```
ArduinoOTA.cpp:391 _runUpdate(): Receive Failed      (error 3)
```

which looks exactly like a firmware bug and is not one.

`ota.sh` avoids this by running the upload step under `/usr/bin/python3`, which
is on the system allowlist. If you would rather use `pio run -e ota -t upload`
directly, allow PlatformIO's Python through once:

```bash
sudo /usr/libexec/ApplicationFirewall/socketfilterfw --add ~/.platformio/penv/bin/python
sudo /usr/libexec/ApplicationFirewall/socketfilterfw --unblockapp ~/.platformio/penv/bin/python
```

Note that `socketfilterfw --getappblocked` reports "permitted" even for
binaries that are in fact blocked, so do not trust it as a check.

## LED reference

**Steady**

| Colour | Meaning |
|---|---|
| 🔴 Red | WiFi down |
| 🟣 Purple | WiFi connected, idle |
| 🟡 Yellow | Server missed its last ping |
| 🟢 Green | Server normal |

**Flashing**

| Colour | Meaning |
|---|---|
| 🔴 Red | Server down, internet up |
| 🟣 Purple | Internet down, WiFi up |
| 🔵 Blue (slow) | One or more sites are down, internet up |
| 🔵 Blue (fast) | OTA update in progress |
| 🟠 Orange (slow) | The server reports a WARNING while this board itself sees green |

Orange is shown only in place of green. Every other state keeps its colour and
wins over orange. It needs a good `level_server=warning` read that is at most
120 s old; `caution` stays green. The board sends no Telegram message for it.
A down site that the user suppressed on the wall page (`suppressed=` in the
verdict, same 120 s freshness rule) does not turn the LED blue; its Telegram
messages and `state.json` entry are unchanged.

The LED is driven by its own FreeRTOS task on core 0, not by the main loop, so
it keeps its rhythm while a check cycle is stuck in a timeout. The blink phase
is taken from the clock rather than toggled, and the current colour is re-sent
every second even when it has not changed, so a missed write cannot leave the
LED dark. (Before 2026-09-24 the loop drove it, and a flash froze -- sometimes
in its "off" half -- for as long as a check blocked.)

## Apple Home (HomeKit)

The board shows up in the Home app as one accessory, **Server Pinger**, with
two contact sensors. Closed means fine, open means a problem.

| Sensor | Opens when |
|---|---|
| **Server** | The LED is flashing red (server down, internet up). Yellow and orange do not open it. |
| **Websites** | At least one site is down and not suppressed, while the server is up (exactly the blue LED rule; a dead server opens only **Server**). |

Use them for notifications or automations ("when Websites opens, tell me").
HomeKit is local only: you need a Home hub (HomePod or Apple TV) for
notifications away from home.

**Pair**

1. Set `HOMEKIT_SETUP_CODE` in `src/secrets.h` to a random 8-digit code (see
   `secrets.example.h`). `12345678`, `87654321` and all-same digits are
   rejected. Without a valid code HomeKit stays off and the serial log says so;
   everything else works as before.
2. Flash the board. Home app -> Add Accessory -> More options -> *Server
   Pinger*, and enter the code. (The accessory is unsigned, so Home warns about
   an "uncertified accessory": continue.)

**Reset pairing** (after removing it in Home, or if Home lost it): open the USB
serial monitor (`pio device monitor`), type `U` and press Enter. That deletes
the pairing data and the board is pairable again. Other HomeSpan serial
commands exist (`?` lists them); `W`/`A` change WiFi credentials, so leave them.

How it fits in: HomeSpan 1.9.1 runs in its own task on core 0 (priority 1, below
the LED task), HAP listens on TCP 8081 (the web endpoints keep port 80), and
HomeSpan's OTA, web log and access point are not enabled, so `ota.sh` works as
before. It is pinned to 1.9.1 because 2.x needs Arduino core 3. The board's
WiFi stays under `main.cpp`; HomeSpan is given the same SSID and password
(it needs them to bring up its server) and never asks for credentials. See
`INTERFACE.md` part I.

## Telegram commands

| Command | Does |
|---|---|
| `/status` | Uptime, boot count, outage totals, per-site availability, RSSI, free heap |
| `/server` | Details from the server itself — uptime, load, CPU temperature, memory, disks, RAID, containers, failed services, power estimate. Fetched over the LAN from `http://192.168.1.200/pinger/status.txt`, which the server regenerates every minute (see its manual, §9) |
| `/check` | Runs a check cycle immediately instead of waiting for the next one |
| `/reboot` | Restarts the board |
| `/help` | Lists the commands and what they do |

The menu Telegram shows when you type `/` is a separate list stored on
Telegram's side (Bot API `setMyCommands`, or BotFather's `/setcommands`) — the
firmware does not register it. When a command is added here, add it there too
(`/server` was added and all five descriptions rewritten to match this table on 2026-09-14).

Anything else — a typo, an unknown slash command, plain text, or a message with
no text at all such as a sticker — gets a short "not a command" reply pointing
at `/help`. `/start`, which Telegram sends when the chat is first opened, shows
the help.

Only messages from the configured chat ID are obeyed. Commands are picked up
every `TG_POLL_MS` (5s), so a reply can lag by that much.

## How the trickier parts work

**Internet outages.** The start is timestamped at the first failed check and
also written to NVS, so a reboot in the middle of an outage does not lose it.
Duration is measured with `millis()` rather than wall clock, so NTP drift
cannot distort it.

**Power outages.** The board cannot know at the instant power dies, so it
writes a timestamp to NVS every 60 seconds. On boot it reads `esp_reset_reason()`;
a power-on or brownout reset plus a stored heartbeat means the power was cut,
and the gap between the last heartbeat and this boot is the outage — accurate
to within one heartbeat interval. The restore time is back-computed as
`now - uptime` rather than "now", because the router usually takes longer to
come back than the board does, and using "now" would inflate the number. The
report is deferred until there is both a connection and a synced clock, since a
mains cut normally takes the router down too.

**OTA reliability.** `ArduinoOTA.handle()` runs in its own FreeRTOS task pinned
to core 0. The main loop can block for 20-30 seconds while HTTP checks time
out, which is long enough for the uploader to give up on the handshake — and
that is exactly when you want to push a fix.

**Failover reports (added 2026-09-24).** The router forwards 443 to
`192.168.1.254`, an address the server holds while its nginx is healthy; when it
is not, the iMac takes the address and serves a "temporarily down" page
(project `~/Projects/mhs-failover` on the iMac). The iMac has no bot token, so
it reports each change here with `POST http://192.168.1.220/failover?state=on`
or `state=off`, and the board sends the Telegram message. Only `192.168.1.202`
and `.254` are accepted (403 otherwise), and only a change of state produces a
message, so a repeated report is harmless. Like OTA, the endpoint is served
from its own task on core 0; the handler only records the change and `loop()`
sends the message, so two TLS clients never run at once. While failed over,
`/status` shows a `Failover:` line. The board is **not** part of the failover
decision -- if it is offline the takeover still happens, only the message is lost.

**Watching the server's service monitor (added 2026-10-09).** The server runs
`service-health-monitor`, which alerts through the server's *own* bot when a
service dies or slows down. Nothing on the server can report that monitor's own
death, so this board does. Each cycle it reads
`http://192.168.1.200/pinger/health-monitor.txt` (same LAN-only vhost as
`/server`), a `key=value` file the monitor rewrites every 15 s: `updated=`,
`state=ok|problems|stopped`, `problems=`, `outbox=`, `tg_fail_since=`. Two bad
cycles in a row (heartbeat older than 150 s, `state=stopped`, or the page not
answering) send **HEALTH MONITOR DOWN**. A `tg_fail_since` older than 15 min
sends **SERVER ALERTS BLOCKED**. The check is skipped while the server is down
(that alert already covers it) and for 5 min after it comes back, so a reboot
has time to start the monitor. Age is the board's NTP clock against the
server's `updated=`; both are NTP-synced, and the margin is minutes. `/status`
shows a `Health monitor:` line. The server's monitor in turn probes this board
(`http://192.168.1.220/`), so each one watches the other.

**`GET /state` (added 2026-10-09)** answers LAN clients only (`192.168.1.x`)
with plain `key=value` text: uptime, server/monitor state, and the title of the
last Telegram message and whether Telegram accepted it. It exists so the server
side can test the board end to end without a USB cable. It holds no secrets and
reads only integers and a spinlock-guarded buffer, never a `String` that
`loop()` changes on the other core.

The exact formats between this board and the wall dashboard ([Dashboard-as-a-Webapp](https://github.com/Parrychan1219/Dashboard-as-a-Webapp), private) are in [INTERFACE.md](INTERFACE.md).

**Netconsole receiver (added 2026-11-01, `ENABLE_NETCONSOLE`).** The server's kernel
sends its console lines (level err and worse) to UDP 6666 (`netconsole.service` on the
server). A hard freeze leaves nothing in the server's journal, so the board keeps the
last 4 KB of lines from `192.168.1.200` (other senders are dropped). `GET /netconsole`
shows them as text (LAN clients only, else 403). A line that contains `Kernel panic`,
`LOCKUP`, `soft lockup`, `BUG:`, `Oops` or `I/O error` sends **SERVER KERNEL MESSAGE**
with the last lines, at most one per 10 min (a later trigger waits for the gap and then
goes out). `PINGER-NC-TEST` triggers it for a test:
`echo "<2>PINGER-NC-TEST" | sudo tee /dev/kmsg` on the server. **SERVER DOWN** also
carries the kept lines when the newest one is at most 15 min old. The receiver runs in
its own task on core 0; the buffer has a mutex and the alert hand-off uses `stateMux`, so
the Telegram call stays in `loop()`. The kernel alert is not muted by a planned power signal.

**`GET /state.json` (added 2026-10-16)** answers LAN clients only (`192.168.1.x`,
else 403) with one JSON object and the headers `Access-Control-Allow-Origin: *`
and `Cache-Control: no-store`: `v`, `uptime_s`, `now` (epoch, 0 if the clock is
not synced), `wifi_rssi`, `internet`, `server_up`, `monitor_up`, `led` (the
current state as text, for example `site_down` or `server_warning`), `cycle_ts`
(epoch when the last cycle ended), `verdict_level`, `verdict_age_s` and one
entry per site (`name`, `up`, `code`, `fails`, `down_since`), plus `power`
(`null`, or `{"type","ts","until","test"}` while a planned power signal is in
force, see below; `/state` has a `power=reboot|shutdown|none` line). It holds no
secrets. `loop()` copies the values into separate variables under the spinlock
(`publishState`); the web task reads only those copies. The wall page and the
server's `wall-status.py` read it. `/state` is unchanged.

**Planned reboot or shutdown (added 2026-10-18).** Before a planned reboot or
poweroff the server (`power-signal.service`) posts
`POST http://192.168.1.220/power?type=reboot|shutdown|clear&ts=<epoch>&window=<s>&settle=<s>[&test=1]`
(no body). Only `192.168.1.200` may (403 otherwise; 405 if not POST; 400 for a
bad `type`, or a `ts`, `window` (reboot) or `settle` (shutdown) that is not a
positive integer, or above 86400). The answer is JSON:
`{"ok":true,"type":"reboot","until":<epoch or 0>,"test":false}` (`until` =
`ts`+`window` for a reboot when the board clock is synced, else 0). The server
sends `window=360`, `settle=300`. A new signal replaces the old one; `clear`
ends the mute at once and sends nothing. The handler only records the request
under the spinlock; `loop()` applies it (`handlePowerPending`), like `/failover`,
and does not depend on `ENABLE_FAILOVER_API` (it has its own `ENABLE_POWER_API`).

At once the board sends `SERVER REBOOTING: mainhomeserver` (with `Signal:
HH:MM:SS` and the latest mute end) or `SERVER SHUTTING DOWN: mainhomeserver`;
both carry a `TEST ` prefix when `test=1`. From then on it keeps checking and
keeps its state, LED and `state.json` exactly as without a signal, and only
drops (does not queue) these alerts: SERVER DOWN/UP, SITE DOWN/UP, HEALTH
MONITOR DOWN/UP, SERVER ALERTS BLOCKED/FLOWING AGAIN and FAILOVER ON/OFF. They
all go through `notifyAlert()`; internet/WiFi messages, the daily report and
command replies still use `notify()` and are not muted.

All timing is `millis()` from the moment the POST is applied, because the board
clock can be unsynced; the server `ts` is only displayed. The mute ends at the
first of:

- **reboot:** the server answers pings and a fresh `verdict.txt` (its `ts` at
  least 15 s after the signal's `ts`, not older than 120 s) says `power=none`;
  or `window` seconds have passed.
- **shutdown:** the server answers pings and a fresh `verdict.txt` says
  `power=none`; or the server has answered pings, without a miss, for `settle`
  seconds. There is no time limit while the server does not answer.

A `verdict.txt` without a `power=` line never ends a mute. When the mute ends
with the server answering, one message `SERVER BACK after reboot|shutdown` says
`Signal:` and `Down for:` (first missed ping to first good ping, `0s` if none
was missed); then the normal SITE DOWN, HEALTH MONITOR DOWN and FAILOVER ON
message follows for whatever is down or on right now. What went down and
recovered inside the mute is never mentioned. If a reboot window ends and the
server does not answer (after one fresh check cycle), the normal `SERVER DOWN:
mainhomeserver` goes out with the extra line `Did not come back after its reboot
signal. Last seen HH:MM:SS with reboot signal.`; the strike logic does not send
it a second time, and the later recovery sends the normal SERVER UP. The mute
lives in RAM: a board restart during it ends it. The exact format is in
[INTERFACE.md](INTERFACE.md) part F.

**Reading the server's verdict (added 2026-10-16).** The server writes its
combined verdict to `http://192.168.1.200/pinger/verdict.txt` every 5 s
(`key=value` lines, then `---` and the items). The board reads only
`level_server=` (`normal`, `caution` or `warning`, which leaves out this
board's own reports), `ts=` and `power=` (`reboot`, `shutdown` or `none`, used
only to end a planned-power mute) and `suppressed=` (site names the user muted
on the wall page), with a 2 s timeout, at most every 15 s while
`loop()` is idle between cycles and once at the end of each cycle. It skips the
read while WiFi is down, while the server looks down, and during OTA. A failed
read changes nothing and sends nothing. `/status` shows a
`Server verdict: <level> (<age> s ago)` line.

## Configuration reference

Tunables live near the top of `src/main.cpp`:

| Setting | Default | Meaning |
|---|---|---|
| `PING_INTERVAL` | 60 s | Main check cycle |
| `SITE_TIMEOUT_MS` | 8 s | Per-site HTTP timeout |
| `SITE_FAIL_STRIKES` | 3 | Consecutive failures before "down" (was 2 until 2026-10-19: a one-off ~10 s Cloudflare stall on the second hop of a redirect, twice in a row, sent a SITE DOWN every few days) |
| `SERVER_FAIL_STRIKES` | 3 | Missed pings before the server is "down" |
| `HEARTBEAT_MS` | 60 s | NVS write interval, sets power-outage resolution |
| `REBOOT_AFTER_MS` | 15 min | Self-reboot if WiFi never returns |
| `TZ_INFO` | `HKT-8` | POSIX timezone string |
| `DIGEST_HOUR` | 9 | Hour for the daily report |
| `TG_POLL_MS` | 5 s | How often Telegram is polled for commands |
| `MONITOR_STALE_SEC` | 150 s | Heartbeat age at which the server's monitor counts as dead |
| `MONITOR_FAIL_STRIKES` | 2 | Bad cycles before "HEALTH MONITOR DOWN" |
| `MONITOR_GRACE_MS` | 5 min | No monitor check this soon after the server comes back |
| `MONITOR_TG_FAIL_SEC` | 15 min | Monitor alive but unable to send this long = "alerts blocked" |
| `VERDICT_TIMEOUT_MS` | 2 s | Timeout for the `verdict.txt` read |
| `VERDICT_POLL_MS` | 15 s | Shortest time between idle `verdict.txt` reads |
| `VERDICT_MAX_AGE_SEC` | 120 s | A `warning` read older than this no longer turns the LED orange |
| `POWER_VERDICT_GUARD_SEC` | 15 s | A `power=none` only ends a mute if `verdict.txt` was written this long after the signal |
| `POWER_MAX_SEC` | 86400 s | `window`/`settle` above this are refused with 400 |
| `ENABLE_HOMEKIT` | 1 | HomeKit accessory (needs `HOMEKIT_SETUP_CODE`) |
| `HOMEKIT_PORT` | 8081 | HAP TCP port |

Keep the site list under about six entries, or a cycle full of timeouts will
run past the next cycle.

## A note on the Arduino core version

`platformio.ini` uses the official `espressif32` platform, which pins **Arduino
core 2.0.17**. The code also builds and runs on core 3.3.10; 2.0.17 is simply
what the official platform ships, and it is fully cached so builds work
offline.

If you want core 3.x, the official platform will not give it to you — use the
community `pioarduino` fork instead by replacing the platform line:

```ini
platform = https://github.com/pioarduino/platform-espressif32/releases/download/<tag>/platform-espressif32.zip
```

Pick `<tag>` from the latest release at
<https://github.com/pioarduino/platform-espressif32/releases>. Expect a large
one-time download. Nothing in the source needs to change.

## Troubleshooting

| Symptom | Cause |
|---|---|
| OTA fails with `Receive Failed` / error 3 | macOS firewall, see above. Not the firmware. |
| `pio device monitor` shows nothing | Wrong port. The CH343 enumerates as `/dev/cu.usbmodem*`. |
| Board never joins WiFi | Static IP clashes with the router's DHCP pool, or wrong SSID. LED stays red. |
| Timestamps say "clock not synced" | NTP has not reached a server yet; outage durations still work. |
| A site flaps up and down | Raise `SITE_FAIL_STRIKES` or `SITE_TIMEOUT_MS`. |
