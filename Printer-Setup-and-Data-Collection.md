<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Printer Setup and Data Collection</h1>
<p>This page explains everything we've done with the printers so far: how we got into them, how we record their data and energy use, where the scripts run, and all the problems we ran into. If you need to set something up again or fix something, start here.</p>
<blockquote>
<p>No passwords, Google URLs or other secrets are on this page because the repo is public. The printers' root passwords are on their touchscreens. For anything else, ask the team.</p>
</blockquote>
<hr>
<h2>Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/bccf9c72-fd93-4db0-91ab-b2f4520150f1?artifact=0ecc192b-4244-4291-bfb1-a65c055144af#1-the-big-picture">The big picture</a></li>
<li><a href="https://claude.ai/chat/bccf9c72-fd93-4db0-91ab-b2f4520150f1?artifact=0ecc192b-4244-4291-bfb1-a65c055144af#2-getting-on-the-network">Getting on the network</a></li>
<li><a href="https://claude.ai/chat/bccf9c72-fd93-4db0-91ab-b2f4520150f1?artifact=0ecc192b-4244-4291-bfb1-a65c055144af#3-getting-into-each-printer">Getting into each printer</a></li>
<li><a href="https://claude.ai/chat/bccf9c72-fd93-4db0-91ab-b2f4520150f1?artifact=0ecc192b-4244-4291-bfb1-a65c055144af#4-measuring-power-with-shelly-plugs">Measuring power with Shelly plugs</a></li>
<li><a href="https://claude.ai/chat/bccf9c72-fd93-4db0-91ab-b2f4520150f1?artifact=0ecc192b-4244-4291-bfb1-a65c055144af#5-the-logger-scripts">The logger scripts</a></li>
<li><a href="https://claude.ai/chat/bccf9c72-fd93-4db0-91ab-b2f4520150f1?artifact=0ecc192b-4244-4291-bfb1-a65c055144af#6-where-the-loggers-run-hosting">Where the loggers run (hosting)</a></li>
<li><a href="https://claude.ai/chat/bccf9c72-fd93-4db0-91ab-b2f4520150f1?artifact=0ecc192b-4244-4291-bfb1-a65c055144af#7-seeing-and-downloading-the-data">Seeing and downloading the data</a></li>
<li><a href="https://claude.ai/chat/bccf9c72-fd93-4db0-91ab-b2f4520150f1?artifact=0ecc192b-4244-4291-bfb1-a65c055144af#8-problems-we-hit-and-how-we-fixed-them">Problems we hit and how we fixed them</a></li>
<li><a href="https://claude.ai/chat/bccf9c72-fd93-4db0-91ab-b2f4520150f1?artifact=0ecc192b-4244-4291-bfb1-a65c055144af#9-where-we-are-now-and-whats-next">Where we are now and what's next</a></li>
<li><a href="https://claude.ai/chat/bccf9c72-fd93-4db0-91ab-b2f4520150f1?artifact=0ecc192b-4244-4291-bfb1-a65c055144af#10-viewing-the-k1-camera-in-a-browser">Viewing the K1 camera in a browser</a></li>
<li><a href="https://claude.ai/chat/bccf9c72-fd93-4db0-91ab-b2f4520150f1?artifact=0ecc192b-4244-4291-bfb1-a65c055144af#11-viewing-the-k2-plus-camera-go2rtc">Viewing the K2 Plus camera (go2rtc)</a></li>
</ol>
<hr>
<h2>1. The big picture</h2>
<p>For every print, we want two things recorded at the same time:</p>

What | Examples | Where it comes from
-- | -- | --
What the printer is doing | Temperatures, how hard the heaters are working, fans, position, progress | The printer itself, through its web API
How much power it's using | Watts, volts, amps, total energy | A Shelly smart plug between the printer and the wall


<p>To record 30 seconds (needs ffmpeg, <code>winget install ffmpeg</code>):</p>
<pre><code>ffmpeg -rtsp_transport tcp -i rtsp://localhost:8554/k2 -t 30 -c copy K2_test.mp4
</code></pre>
<h3>Things to know</h3>
<ul>
<li><strong>Only one connection at a time.</strong> The K2 only lets one thing connect to its camera. Run go2rtc on <strong>one</strong> laptop only. Everyone else can watch through it at <code>http://&lt;that laptop's IP&gt;:1984</code> (find the IP with <code>ipconfig</code>). The host laptop's firewall has to allow go2rtc.</li>
<li>This also means the Creality app and go2rtc can't both use the camera at the same time.</li>
<li><strong>If it doesn't work on another laptop:</strong> make sure go2rtc is closed on every other laptop, right-click <code>go2rtc.exe</code> and <code>go2rtc.yaml</code> → Properties → tick <strong>Unblock</strong>, allow go2rtc in Windows Firewall, and check you're on the printer Wi-Fi.</li>
<li>go2rtc also runs on the Raspberry Pi, so once the Pi arrives it will run go2rtc permanently, and the failure detector and everyone else will view the camera through the Pi.</li>
<li>We first tried a Python WebRTC script (<code>aiortc</code>). It found the camera and got as far as connecting, but the K2 never finished the secure handshake with it, so go2rtc is the way in.</li>
</ul>
<hr>
<p><strong>Related:</strong> [[Lab Log 2026_10_23]] · [[Lab Log 2026_10_30]] · [[Lab Log 2026_11_13]] · [[Lab Log 2026_11_26]] · Back to [[Home]]</p></body></html><!--EndFragment-->
</body>
</html># Printer Setup and Data Collection

This page explains everything we've done with the printers so far: how we got into them, how we record their data and energy use, where the scripts run, and all the problems we ran into. If you need to set something up again or fix something, start here.

> No passwords, Google URLs or other secrets are on this page because the repo is public. The printers' root passwords are on their touchscreens. For anything else, ask the team.

---

## Contents
1. [[The big picture](https://claude.ai/chat/bccf9c72-fd93-4db0-91ab-b2f4520150f1?artifact=0ecc192b-4244-4291-bfb1-a65c055144af#1-the-big-picture)](#1-the-big-picture)
2. [[Getting on the network](https://claude.ai/chat/bccf9c72-fd93-4db0-91ab-b2f4520150f1?artifact=0ecc192b-4244-4291-bfb1-a65c055144af#2-getting-on-the-network)](#2-getting-on-the-network)
3. [[Getting into each printer](https://claude.ai/chat/bccf9c72-fd93-4db0-91ab-b2f4520150f1?artifact=0ecc192b-4244-4291-bfb1-a65c055144af#3-getting-into-each-printer)](#3-getting-into-each-printer)
4. [[Measuring power with Shelly plugs](https://claude.ai/chat/bccf9c72-fd93-4db0-91ab-b2f4520150f1?artifact=0ecc192b-4244-4291-bfb1-a65c055144af#4-measuring-power-with-shelly-plugs)](#4-measuring-power-with-shelly-plugs)
5. [[The logger scripts](https://claude.ai/chat/bccf9c72-fd93-4db0-91ab-b2f4520150f1?artifact=0ecc192b-4244-4291-bfb1-a65c055144af#5-the-logger-scripts)](#5-the-logger-scripts)
6. [[Where the loggers run (hosting)](https://claude.ai/chat/bccf9c72-fd93-4db0-91ab-b2f4520150f1?artifact=0ecc192b-4244-4291-bfb1-a65c055144af#6-where-the-loggers-run-hosting)](#6-where-the-loggers-run-hosting)
7. [[Seeing and downloading the data](https://claude.ai/chat/bccf9c72-fd93-4db0-91ab-b2f4520150f1?artifact=0ecc192b-4244-4291-bfb1-a65c055144af#7-seeing-and-downloading-the-data)](#7-seeing-and-downloading-the-data)
8. [[Problems we hit and how we fixed them](https://claude.ai/chat/bccf9c72-fd93-4db0-91ab-b2f4520150f1?artifact=0ecc192b-4244-4291-bfb1-a65c055144af#8-problems-we-hit-and-how-we-fixed-them)](#8-problems-we-hit-and-how-we-fixed-them)
9. [[Where we are now and what's next](https://claude.ai/chat/bccf9c72-fd93-4db0-91ab-b2f4520150f1?artifact=0ecc192b-4244-4291-bfb1-a65c055144af#9-where-we-are-now-and-whats-next)](#9-where-we-are-now-and-whats-next)
10. [[Viewing the K1 camera in a browser](https://claude.ai/chat/bccf9c72-fd93-4db0-91ab-b2f4520150f1?artifact=0ecc192b-4244-4291-bfb1-a65c055144af#10-viewing-the-k1-camera-in-a-browser)](#10-viewing-the-k1-camera-in-a-browser)
11. [[Viewing the K2 Plus camera (go2rtc)](https://claude.ai/chat/bccf9c72-fd93-4db0-91ab-b2f4520150f1?artifact=0ecc192b-4244-4291-bfb1-a65c055144af#11-viewing-the-k2-plus-camera-go2rtc)](#11-viewing-the-k2-plus-camera-go2rtc)

---

## 1. The big picture

For every print, we want two things recorded at the same time:

| What | Examples | Where it comes from |
|---|---|---|
| **What the printer is doing** | Temperatures, how hard the heaters are working, fans, position, progress | The printer itself, through its web API |
| **How much power it's using** | Watts, volts, amps, total energy | A Shelly smart plug between the printer and the wall |

A small Python script (the **logger**) runs all the time, watches the printer, and saves **one CSV file per print** with both of these in the same rows.

```
             Printer router (192.168.1.x)
 ┌──────────────────────────────────────────────────────┐
 │  K2 Plus (.3)  runs: its own logger                  │
 │                      a logger for the SL1S too       │
 │  K1 (.4)       runs: its own logger                  │
 │  Shelly plug (.11) on the K1, read by its logger     │
 │  SL1S (.8)     read over Wi-Fi by the K2 Plus        │
 │  Shelly plug (.9) on the K2 Plus, read by its logger │
 └──────────────────────────────────────────────────────┘
```

---

## 2. Getting on the network

- The printers have their **own router**, separate from the uni network. **You can't reach them from eduroam.**
- So before doing anything, connect your laptop to the **printer router's Wi-Fi**.
- Not sure which network you're on? Run `ipconfig` in Windows. If your address starts with **192.168.1.** you're good. If it starts with 10.x, you're still on eduroam.

| Device | IP right now | What it is | How we read it |
|---|---|---|---|
| Creality K2 Plus | 192.168.1.3 | FDM printer | Moonraker (port 7125) |
| Creality K1 | 192.168.1.4 | FDM printer | Moonraker (port 7125) |
| Prusa SL1S | 192.168.1.8 | Resin printer | PrusaLink (normal web page) |
| Prusa CW1S | none | Wash and cure station | No network, so plug only |
| Shelly plug (K2 Plus) | 192.168.1.9 | Smart plug | Its own little API |
| Shelly plug (K1) | 192.168.1.11 | Smart plug | Its own little API |

> **The IPs can change** when the router or a printer restarts (the K2 Plus has jumped between .3 and .4 already). If a link stops working, check the printer's touchscreen: **Settings → Network**. We still need to fix the IPs on the router.

Quick way to check you can reach a printer (Windows PowerShell):

```
Test-NetConnection 192.168.1.3 -Port 7125
```

If it says `TcpTestSucceeded : True`, you're connected.

---

## 3. Getting into each printer

### Creality K2 Plus and K1

These run **Klipper**, which comes with two handy extras:
- **Moonraker**: a web API on **port 7125**. You ask it a question in the browser and it answers with the printer's live data.
- **Fluidd**: a dashboard on **port 4408** where you can see the printer live.

| | K2 Plus | K1 |
|---|---|---|
| Moonraker and Fluidd | Already there | **Weren't there** (factory firmware). We turned on root and installed them ourselves |
| Root access | Turned on from the touchscreen | Turned on from the touchscreen |
| Root password | Touchscreen: Settings → Root account information | Touchscreen |
| Where files are kept permanently | `/mnt/UDISK` | `/usr/data` |

Useful links (swap in the IP):
- Dashboard: `http://<IP>:4408`
- Basic printer info: `http://<IP>:7125/printer/info`
- Some live data: `http://<IP>:7125/printer/objects/query?extruder&heater_bed&print_stats`

To log in to the printer from your laptop (you'll need this to install the logger):

```
ssh root@<IP>
```

### Prusa SL1S (resin)

- This one runs Prusa's own system, not Klipper. **You can't log in to it** (SSH gives "Connection refused"), so we can't install anything on it.
- What it does have is **PrusaLink**: a web page and API on its IP.
- The login is on the touchscreen: **Settings → Network → Login credentials** (the username is usually `maker`).
- Go to `http://192.168.1.8` in your browser and log in to see it.
- The bit we actually use is `http://192.168.1.8/api/v1/status`, which tells us its state, temperatures, fans, and progress during a print.

### Prusa CW1S (wash and cure)

- No network at all, so the only way to measure it is with a **smart plug**.
- It still matters: the real energy cost of a resin part is the print (SL1S) **plus** washing, drying and curing (CW1S).

---

## 4. Measuring power with Shelly plugs

We use **Shelly Plus Plug UK** plugs (the Wi-Fi ones). The lab also has Shelly **Wave** plugs, but those **don't work** for this: they need a separate hub and can't run scripts.

Each plug has its own web page (`http://192.168.1.9`) that shows live power, and an API we can ask:

```
http://192.168.1.9/rpc/Switch.GetStatus?id=0
```

This gives back the watts (`apower`), volts (`voltage`), amps (`current`) and total energy in Wh (`aenergy.total`).

### Setting up a new plug
1. Plug it in. On your phone or laptop, join the plug's own Wi-Fi (`ShellyPlusPlugUK-xxxx`) and go to `http://192.168.33.1`.
2. Go to **Settings → Wi-Fi** and connect it to the **printer router's Wi-Fi**. (If you skip this, the plug can't talk to anything else.)
3. Find its new IP in the router's device list and open it in your browser.
4. Update the firmware and check the time is right.

We've done power logging two ways.

### Way 1: plug sends data to Google Sheets (what we did first)

The plug can run its own small script (Scripts → Create script). Ours read the power every second, bundled 30 readings together, and sent them every 30 seconds to a **Google Apps Script**, which wrote them into a **Google Sheet**.

- Every plug runs the **exact same script** and sends its own built-in **ID**.
- A **`Plugs` tab** in the Sheet says which ID belongs to which printer (column A = plug ID, column B = printer name like `k2plus`). Each printer gets its own tab.
- Columns: `Date | Time | Unix Time | Watts | Volts | Amps` (UK time).
- If the internet drops, the plug holds on to up to 10 minutes of readings and sends them when it's back.

The plug script (put in your own URL and key, and **never** commit them):

```javascript
let URL = "PASTE_EXEC_URL_HERE";
let KEY = "PASTE_PASSWORD_HERE";
let DEVICE = Shelly.getDeviceInfo().id;
let BATCH = 30;
let MAX_BUF = 600;
let buf = [];
let busy = false;

function sample() {
  let s = Shelly.getComponentStatus("switch", 0);
  let t = Shelly.getComponentStatus("sys").unixtime;
  if (s === null || t === null) return;
  buf.push([t, s.apower, s.voltage, s.current]);
  if (buf.length > MAX_BUF) buf.splice(0, buf.length - MAX_BUF);
  if (buf.length >= BATCH && !busy) flush();
}

function flush() {
  busy = true;
  let out = buf.slice(0, 120);
  buf.splice(0, out.length);
  Shelly.call("HTTP.POST",
    { url: URL, body: JSON.stringify({ k: KEY, dev: DEVICE, d: out }),
      content_type: "application/json", timeout: 15 },
    function (res, err) {
      busy = false;
      if (err === 0 && (res.code === 200 || res.code === 302 || res.code === 405)) {
        print("OK sent", out.length, "rows");
      } else {
        for (let i = out.length - 1; i >= 0; i--) buf.splice(0, 0, out[i]);
        print("send failed, will retry");
      }
    });
}

Timer.set(1000, true, sample);
```

Setting up the Google side (in the Sheet: Extensions → Apps Script):
- Paste in the receiver script. It checks the key, finds the printer's name in `Plugs`, and adds the rows to that printer's tab.
- **Deploy → New deployment → Web app**, set Execute as **Me** and Who has access to **Anyone**.
- Every time you change the script: **Manage deployments → Edit → New version → Deploy**. The URL stays the same.
- Use a **personal Gmail**. Uni accounts won't let you pick "Anyone".

### Way 2: the logger asks the plug directly (what we use now)

**What went wrong with Way 1:** the plug was busy sending to Google every 30 seconds, so when the printer logger asked it for a reading, it often didn't answer in time. In one test print, only **68 of 594** rows had power in them.

**What we changed:**
- **Turned off the Google script** on the K2 Plus's plug (Scripts → stop `powerlog`, and turn off Run on startup).
- Now the **printer logger asks the plug for its reading** every time it writes a row. So the power ends up in **the same row** as the printer data, with the same timestamp. No second file, no lining up clocks.
- Next print: power in **717 of 717** rows.

Way 1 is still handy for things that don't have a logger, like the CW1S.

---

## 5. The logger scripts

Everything is in `src/printer_logger/`. It only uses standard Python, so there's nothing extra to install. The loggers **only read** data; they never tell the printers to do anything.

| File | What it's for |
|---|---|
| `log_watch.py` | The logger for the Klipper printers (K2 Plus and K1) |
| `log_prusalink.py` | The logger for the SL1S (through PrusaLink) |
| `install.sh` / `uninstall.sh` | Put the logger on / take it off the K2 Plus |
| `install_k1.sh` / `uninstall_k1.sh` | Same for the K1 |
| `install_sl1s.sh` | Puts the SL1S logger on the K2 Plus |

### How it works
1. When nothing's happening, it checks the printer every **30 seconds**.
2. As soon as the printer **starts heating up or printing**, it opens a new CSV and saves a row roughly **every second** (about every 1.3 s in practice).
3. When the print finishes, it keeps going for another **5 minutes** so we can see it cool down, then saves the file.
4. If the printer drops off the network, it just keeps trying and carries on when it's back.

So every file has three parts: **warm-up** (heating up, uses the most power), **printing**, and **cool-down**.

### What the printers give us and what we save

#### K2 Plus and K1 (from Moonraker)

Moonraker splits the printer's info into "objects" (you can see them all at `http://<IP>:7125/printer/objects/list`). We only ask for the ones we need, so the logger stays light.

| Moonraker object | What's in it | What we call it in the CSV |
|---|---|---|
| `extruder` (the nozzle) | `temperature`, `target`, `power` (0–1), plus some extras | Nozzle Temp (C), Nozzle Target (C), Nozzle Heater (%) |
| `heater_bed` | `temperature`, `target`, `power` (0–1) | Bed Temp (C), Bed Target (C), Bed Heater (%) |
| `heater_generic chamber_heater` (K2 Plus only) | `temperature`, `target`, `power` | Chamber Temp (C), Chamber Target (C), Chamber Heater (%) |
| `temperature_sensor chamber_temp` (K2 Plus only) | `temperature`, lowest and highest seen | Chamber Air Temp (C) |
| `print_stats` | `state` (standby, printing, paused, complete, cancelled, error), `filename`, how long it's been printing, filament used, current and total layer | Print Status, File, Print Time (min), Filament Used (m), Layer, Total Layers |
| `virtual_sdcard` | `progress` (0–1), how far through the file it is | Progress (%), File Position (byte) |
| `motion_report` | Where the nozzle is right now (X, Y, Z) and how fast it's moving | X (mm), Y (mm), Z Height (mm), Speed (mm/s) |
| `gcode_move` | Speed multiplier and a few other settings | Speed Factor (%) |
| `fan` (part cooling fan) | `speed` (0–1) | Part Fan (%) |
| `heater_fan hotend_fan` | `speed` | Hotend Fan (%) |
| `heater_fan chamber_fan` (K2 Plus) | `speed` | Chamber Fan (%) |
| `idle_timeout` | `state` (Idle, Ready, Printing) | Printer Status |
| `exclude_object` | Which object on the plate it's printing now | Current Object |

There's more we **don't save yet**, like `toolhead` (speed and acceleration limits), `system_stats` (the printer's CPU and memory), `mcu` (control board stats), other sensors and fans, and on the K2 Plus the CFS multi-colour box.

Good to know:
- The heater "power" is **how hard the heater is being pushed** (0–100%), not actual watts. For real watts, look at the plug columns.
- The K1 has no chamber heater or chamber fan, so those columns are just empty in K1 files.
- Layer and Total Layers only fill in if the slicer adds layer info to the file. If they're empty, use Progress (%) and Z Height instead.

#### SL1S (from PrusaLink `/api/v1/status`)

| Part of the reply | What's in it | What we call it in the CSV |
|---|---|---|
| `printer` | `state` (READY, PRINTING, PAUSED, FINISHED, BUSY...) | Printer State |
| `printer` | UV LED, room (ambient) and CPU temperature | UV LED Temp (C), Ambient Temp (C) (CPU is only in Raw for now) |
| `printer` | The three fans, whether the cover's closed, calibration and status flags | Only in Raw for now (we'll add columns) |
| `job` (only during a print) | Progress, time printing, time left, file name, layer, exposure time, resin used and left | File, Progress (%), Print Time (min), Time Left (min), Layer, Total Layers, Exposure Time (s), Resin Used (ml), Resin Remaining (ml) |
| `storage` | Internal and USB storage space | Not saved |

There's also a **Raw** column with a short copy of everything the SL1S sent. That's because the exact names can change between firmware versions, so this way nothing gets lost. Once we've checked a real print, we'll turn anything useful into proper columns.

#### Shelly plug (`/rpc/Switch.GetStatus?id=0`)

| Field | What it means | What we call it in the CSV |
|---|---|---|
| `apower` | Power right now (W) | Power (W) |
| `voltage` | Mains voltage (V) | Voltage (V) |
| `current` | Current (A) | Current (A) |
| `aenergy.total` | Total energy the plug has counted (Wh) | Energy Total (Wh) |
| `aenergy.by_minute` | Energy for each of the last 3 minutes | Not saved |
| `freq` | Mains frequency (Hz) | Not saved |
| `temperature` | How warm the plug is inside | Not saved |
| `output` | Whether the plug is switched on | Not saved |

> **How much energy a print used:** take the last row's Energy Total and subtract the first row's. This is spot on, even with gaps between readings, because the plug keeps counting the whole time.

#### Columns the logger adds itself

| Column | What it means |
|---|---|
| Date, Time | UK date and time of the reading |
| Elapsed (s) | Seconds since this recording started |
| Unix Time | Timestamp in UTC; best one to use when matching data between files |

> To see if it's actually printing, look at **Print Status**. **Printer Status** just means "busy", so it can say "Printing" while it's only heating up.

### File names and folders
- Files are named like `K2Plus_<date>_<time>_<model>.csv`, `K1_..._<model>.csv`, `SL1S_..._<model>.csv`.
- If something heated up but nothing was printed, the file ends in `_heating_only.csv`. If a heater is left on with no print, recording stops after 10 minutes.
- While it's still recording, the file ends in `.csv.partial`.
- If a recording gets cut off (power cut, restart), it's moved into an **`incomplete/`** folder with `_INCOMPLETE` in the name.

(These last three are in logger v1.3.0, which still needs installing at the lab.)

---

## 6. Where the loggers run (hosting)

"Hosting" just means the logger runs on something that's **always on**, so it records every print by itself without anyone's laptop. The install scripts copy the logger onto the printer and set it up so it **starts when the printer turns on** and **restarts itself** if it ever crashes.

Do all of this from a laptop on the printer router, in the `printer_logger` folder (open the folder, type `cmd` in the address bar, press Enter).

### K2 Plus

```
scp -O log_watch.py install.sh uninstall.sh root@192.168.1.3:/tmp/
ssh root@192.168.1.3
cd /tmp
SHELLY_IP=192.168.1.9 sh install.sh
```

- You should see `OK: logger is running.` and `Shelly plug: 192.168.1.9 (power added to every row)`.
- Files go to `/mnt/UDISK/printer_data/logs/smartfactory/`.
- No plug? Just leave out the `SHELLY_IP=...` bit.

### K1

```
scp -O log_watch.py install_k1.sh uninstall_k1.sh root@192.168.1.4:/tmp/
ssh root@192.168.1.4
cd /tmp
sh install_k1.sh
```

- Files go to `/usr/data/printer_data/logs/smartfactory/`.
- For a fresh install with the plug, use `SHELLY_IP=192.168.1.11 sh install_k1.sh`.

#### Adding the plug to a K1 logger that's already installed (what we did on 26 Nov)

The K1 logger's start-up settings are in `/usr/data/smartfactory/run.sh`. Before the plug arrived it ran with `--shelly ""` (no plug), so the power columns were empty.

```
ssh root@192.168.1.4

# check the K1 can reach the plug
python3 -c "import urllib.request as u; print(u.urlopen('http://192.168.1.11/rpc/Switch.GetStatus?id=0', timeout=3).read()[:200])"

# see the current setting
grep -n shelly /usr/data/smartfactory/run.sh

# put the plug's IP in
sed -i 's/--shelly ""/--shelly "192.168.1.11"/' /usr/data/smartfactory/run.sh

# restart the logger so it picks it up
/etc/init.d/S99smartfactory_logger stop
/etc/init.d/S99smartfactory_logger start

# check: the line should end with --shelly 192.168.1.11
ps | grep -i log_watch | grep -v grep
```

> The K1 is still on the older logger version, which marks cut-off files with `_INCOMPLETE` in the name instead of using the `incomplete/` folder. It still needs updating to v1.3.0.

### SL1S (runs on the K2 Plus)

We can't put anything on the SL1S, so the K2 Plus runs a **second logger** that reads the SL1S over Wi-Fi.

```
scp -O log_watch.py log_prusalink.py install_sl1s.sh root@192.168.1.3:/tmp/
ssh root@192.168.1.3
cd /tmp
SL1S_IP=192.168.1.8 SL1S_USER=maker SL1S_PASS=<password> sh install_sl1s.sh
```

- It tests the connection first (something like `API mode: v1 | state: READY`), then says `OK: SL1S logger is running (on this K2 Plus).`
- Files go to `/mnt/UDISK/printer_data/logs/smartfactory_sl1s/`.
- **The K2 Plus has to be switched on** for the SL1S to get logged.
- If you see `Command failed: Not found` the first time, don't worry, it's harmless.

To test the SL1S connection yourself (while logged in to the K2 Plus):

```
cd /mnt/UDISK/smartfactory
SF_PL_USER=maker SF_PL_PASS=<password> python3 log_prusalink.py --ip 192.168.1.8 --test
```

### Is it running?

```
ps | grep log_ | grep -v grep
tail -n 10 /mnt/UDISK/printer_data/logs/smartfactory/logger.log
```

You want to see `logger ... started` and `printer reachable`.

### Taking a logger off
- K2 Plus: copy `uninstall.sh` to `/tmp` again, then `sh /tmp/uninstall.sh`
- K1: `sh /usr/data/smartfactory/uninstall_k1.sh`
- SL1S: `/etc/init.d/smartfactory_sl1s stop` then `/etc/init.d/smartfactory_sl1s disable`

Your saved CSVs are never deleted when you uninstall.

> `/tmp` gets wiped whenever a printer restarts. That's fine, we only use it to hold the files while installing.

---

## 7. Seeing and downloading the data

The CSVs are saved where Moonraker can see them, so you can get them straight from your browser. (For SL1S files, use the K2 Plus's IP and the `smartfactory_sl1s` folder.)

| What you want | Link or command |
|---|---|
| See the list of files (tick Pretty-print) | `http://<IP>:7125/server/files/list?root=logs` |
| Download a file | `http://<IP>:7125/server/files/logs/smartfactory/<FILE NAME>.csv` |
| See the logger's own log | `http://<IP>:7125/server/files/logs/smartfactory/logger.log` |
| See what's been recorded so far during a print | Same download link, but ending in `.csv.partial` |
| Download everything at once (PowerShell) | `scp -O -r root@<IP>:/mnt/UDISK/printer_data/logs/smartfactory C:\Users\<you>\Downloads\printer_logs` |
| Watch new rows appear live (logged in to the printer) | `tail -f /mnt/UDISK/printer_data/logs/smartfactory/*.partial` |

On the K1 the folder is `/usr/data/printer_data/logs/smartfactory` instead.

> The download link has to end with a **file name**. If you stop at `/logs/` you'll get a "not a file" error.

After each lab session, copy the CSVs to the **shared drive**, not GitHub (long prints make big files).

### Example: one print on the K2 Plus (10 Nov)

| Part | How long | Energy | Power |
|---|---|---|---|
| Warm-up | 3 min | about 26.6 Wh | peaked at 1,034 W (bed heater flat out) |
| Printing | 7.4 min | 24.4 Wh | about 140–250 W |
| Cool-down | 5 min | about 2.5 Wh | about 25–30 W |
| **Total** | 15.4 min | **52.9 Wh** | |

The warm-up used about **half** the energy of this short print and caused nearly all of the peak. That's why spreading out warm-ups is the main thing the scheduling can do to cut power spikes.

---

## 8. Problems we hit and how we fixed them

| Problem | Why it happened | How we fixed it |
|---|---|---|
| Couldn't reach any printer | Laptop was on eduroam | Connect to the printer router's Wi-Fi |
| Links suddenly stopped working | The printer's IP changed (K2 Plus .4 ↔ .3, plug .2 → .9) | Check Settings → Network for the new IP; fixing IPs on the router is still to do |
| Logger stopped overnight | It was running on a laptop that went to sleep | Moved the logger onto the printer itself |
| No Moonraker on the K1 | It was on factory firmware | Turned on root and installed Moonraker and Fluidd |
| Couldn't install anything on the SL1S | No SSH ("Connection refused") | Run the SL1S logger on the K2 Plus and read the SL1S through PrusaLink |
| Plug wasn't sending anything | It was still on its setup hotspot, and the script wasn't started | Connected it to the router Wi-Fi, started the script, turned on Run on startup |
| Google said 403 | The script wasn't redeployed or approved properly | Redeployed as a New version, ran it once to approve it, set access to "Anyone" |
| Plug said 405 even though the data got there | The plug follows Google's redirect the wrong way | Told the plug script to treat 405 as success |
| Power missing from most rows (68 of 594) | The plug was busy sending to Google and too slow to answer the logger | Turned off the Google script; the logger now reads the plug directly (717 of 717) |
| A CSV kept growing after the print | A heater was left on with no print, and the logger counts heaters as "busy" | v1.3.0 stops after 10 minutes of heating with nothing printing |
| K1 files had no power data | The K1 logger was running with `--shelly ""` (no plug set) | Added the K1 plug's IP (.11) to `run.sh` and restarted the logger |
| The dragon CSV looked stuck as `.partial` | The K1's copy was actually complete; the `.partial` came from the K2, which runs v1.3.0 | Still to check on the K2 (was the logger stopped, or the printer turned off before the 5-minute cool-down?) |
| Couldn't find the K2 camera in Moonraker or at `/webcam/?action=stream` | The K2 doesn't use a normal stream. Creality's `cam_app` and WebRTC service send it on port 8000 | Use go2rtc (section 11) |
| Python WebRTC script (`aiortc`) connected but never got video | The K2's WebRTC never completed the secure handshake with `aiortc`, even with the firewall off | Switched to go2rtc, which works first time |
| Camera works on one laptop but not two at once | The K2 only allows one camera connection at a time | Run go2rtc on one machine only; everyone else views through it |
| go2rtc didn't work on a second laptop | Windows blocked the downloaded file / firewall / camera already in use | Unblock the files, allow go2rtc in the firewall, close go2rtc on the other laptop |
| Confusing file names, unfinished files mixed in | Recording started before the model name was known | v1.3.0 adds the model name at the end and moves unfinished files to `incomplete/` |

---

## 9. Where we are now and what's next

| What | Status |
|---|---|
| K2 Plus logger with power | Running |
| K1 logger | Running, plug added (.11) on 26 Nov; check the next print has power |
| K1 logger version | Still on the older version; needs updating to v1.3.0 |
| SL1S logger (on the K2 Plus) | Running (no plug yet) |
| Logger v1.3.0 fixes | Ready, needs installing and testing at the lab |
| Shelly plug for K1 | Set up at 192.168.1.11 |
| Shelly plugs for SL1S and CW1S | Still to set up |
| K2 Plus camera | Working through go2rtc (section 11) |
| K1 camera | Working through mjpg_streamer (section 10); to add to go2rtc |
| CW1S power logging | Once its plug arrives |
| Raspberry Pi server | Planned: one always-on Pi runs all the loggers and reads every printer over Wi-Fi, so nothing has to run on the printers |
| Fixed IPs on the router | Still to do |

## 10. Viewing the K1 camera in a browser

The K1 has a Creality AI camera installed. We can use the MJPEG streamer already on the printer to view the camera through a browser.

1. Connect your laptop to the printer router's Wi-Fi and make sure the K1 is switched on.
2. Open PowerShell and log in to the K1:

   ```bash
   ssh root@192.168.1.4
   ```
3. Once logged in, run:

   ```bash
   mjpg_streamer -i "/usr/lib/mjpg-streamer/input_memfd.so -t 0" -o "/usr/lib/mjpg-streamer/output_http.so -p 8080 -n"
   ```

4. Open [http://192.168.1.4:8080/?action=stream](http://192.168.1.4:8080/?action=stream) in your browser to view the live feed.

> The streamer needs to be started again after a printer restart. No configuration files are changed and the existing camera services are left running. The stream has no login, so only use it on the printer's local network. We still need to check that it works alongside AI failure detection.

## 11. Viewing the K2 Plus camera (go2rtc)

The K2 Plus camera **doesn't** show up in Moonraker, and the usual `/webcam/?action=stream` link doesn't work. Creality runs it through its own services (`cam_app` and `webrtc`), which send the video over **WebRTC** on **port 8000** at `/call/webrtc_local`. A browser can't open that directly, so we use a free tool called **go2rtc**, which connects to it and turns it into normal links.

### Setting it up (Windows)

1. Connect your laptop to the **printer router's Wi-Fi**.
2. Download `go2rtc_win64.zip` from https://github.com/AlexxIT/go2rtc/releases/latest (under **Assets**) and extract it into a folder.
3. In the same folder, make a file called `go2rtc.yaml` (in Notepad, Save As → "All files", so it isn't `go2rtc.yaml.txt`) containing:

   ```yaml
   streams:
     k2: webrtc:http://192.168.1.3:8000/call/webrtc_local#format=creality
   ```

4. Double-click `go2rtc.exe`. If Windows warns you, click **More info → Run anyway**. If it asks about the firewall, click **Allow**. Leave the black window open.
5. Open **http://localhost:1984** in your browser and click **stream** next to `k2`.

### Useful links (while go2rtc is running)

| What | Link |
|---|---|
| Live view and stream list | `http://localhost:1984` |
| Single photo (what the detector will use) | `http://localhost:1984/api/frame.jpeg?src=k2` |
| MJPEG stream | `http://localhost:1984/api/stream.mjpeg?src=k2` |
| RTSP stream (for recording) | `rtsp://localhost:8554/k2` |

To record 30 seconds (needs ffmpeg, `winget install ffmpeg`):

```
ffmpeg -rtsp_transport tcp -i rtsp://localhost:8554/k2 -t 30 -c copy K2_test.mp4
```

### Things to know

- **Only one connection at a time.** The K2 only lets one thing connect to its camera. Run go2rtc on **one** laptop only. Everyone else can watch through it at `http://<that laptop's IP>:1984` (find the IP with `ipconfig`). The host laptop's firewall has to allow go2rtc.
- This also means the Creality app and go2rtc can't both use the camera at the same time.
- **If it doesn't work on another laptop:** make sure go2rtc is closed on every other laptop, right-click `go2rtc.exe` and `go2rtc.yaml` → Properties → tick **Unblock**, allow go2rtc in Windows Firewall, and check you're on the printer Wi-Fi.
- go2rtc also runs on the Raspberry Pi, so once the Pi arrives it will run go2rtc permanently, and the failure detector and everyone else will view the camera through the Pi.
- We first tried a Python WebRTC script (`aiortc`). It found the camera and got as far as connecting, but the K2 never finished the secure handshake with it, so go2rtc is the way in.

---

**Related:** [[Lab Log 2026_10_23]] · [[Lab Log 2026_10_30]] · [[Lab Log 2026_11_13]] · [[Lab Log 2026_11_26]] · Back to [[Home]]