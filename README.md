<p align="center">
  <img src="docs/screenshots/banner.png" alt="FSEPocket 2000 — an FSEconomy client for MSFS 2024, dressed up as a 2003 Pocket PC">
</p>

<p align="center"><b>An FSEconomy client for Microsoft Flight Simulator 2024 (MSFS 2024), dressed up as a 2003 Pocket PC.</b><br>
Free FSE flight tracker: auto start &amp; end, fuel and payload cross-check, moving map, jobs and rentals, automatic updates.</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ Download FSEPocket.exe</b></a> &nbsp;·&nbsp;
  <a href="#-automatic-updates">Automatic updates</a> &nbsp;·&nbsp;
  <a href="#-security--privacy">Security</a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Changelog</a> &nbsp;·&nbsp;
  <a href="../../issues/new/choose">Report a bug</a>
</p>

**FSEPocket 2000** does the job of the official FSEconomy clients: it starts and ends your flights on
FSE, reports your fuel and watches the FSE rules. On top of that it gives you a pre-flight checklist, a
moving map, your job list, a DOS console and a paper receipt when your flight is logged. All of it
runs on a Windows Mobile 2003 handheld that sits next to your sim.

<p align="center">
  <img src="docs/screenshots/today.png" width="250" alt="Today: pre-flight checklist">
  <img src="docs/screenshots/map.png" width="250" alt="Moving map">
  <img src="docs/screenshots/jobs.png" width="250" alt="Jobs">
</p>

## 🚀 Getting started

1. **[Download `FSEPocket.exe`](../../releases/latest)** and put it in its own folder, for example
   `C:\FSEPocket\`. It also creates a folder next to itself on first start.
2. Start **MSFS 2024**, then FSEPocket. Nothing to install.
3. On the **Setup** page, log in with your FSE user name and password.
4. Load into a flight where your FSE aircraft is rented and follow the checklist on **Today**.
   Release the brake and roll: the flight starts by itself. Park after landing: it's logged by itself.

> **Only download FSEPocket from this page.** It never comes as a .zip, an installer or from another
> website. If a copy has been changed by someone, FSEPocket warns you when it starts.

> The first time, Windows may say *"Windows protected your PC"* because the exe isn't code-signed
> yet. Click **More info → Run anyway**.

Not tested with MSFS 2020.

## 🔄 Automatic updates

**FSEPocket keeps itself up to date.** Every time you start it, it checks for a new version. If there
is one, it downloads it, installs it and restarts. That takes a few seconds, and you never download
anything by hand again.

- It only checks **when it starts**, never in the middle of a flight.
- It downloads **only what changed**: usually well under 1 MB, checked against the signature like a full download.
- Your **logins, access key and aircraft settings are kept** across updates.
- Offline, or GitHub not answering? It just starts the version you have.

## 🔒 Security & privacy

**Updates are signed.** Every release is signed with the author's private key (ECDSA P-256). That key
lives offline on the author's PC, not on GitHub. Before installing anything, FSEPocket checks the
download against the public key built into the app. A file that doesn't match is refused and deleted,
and the current version keeps running. Someone who broke into this GitHub page still could not push a
fake update to your PC.

**Your FSE password and access key are encrypted** with Windows' own data protection (DPAPI), tied to
your Windows user account. The saved file is useless on another PC or another Windows user. They are
only ever sent to **fseconomy.net, over HTTPS**.

**Your data stays on your PC.** Everything FSEPocket keeps (settings, aircraft profiles, log, map
cache) is in the `FSEPocket Data and Readme` folder next to the exe. There are no analytics and no
tracking. Apart from FSE, it only downloads public data: map tiles, weather, radar, airport and
airspace lists, and updates. Delete the folder to forget everything.

**During the closed beta**, activating sends your key and FSE user name to FSEPocket's activation
service, so each key works for one FSE account only. That's all it keeps: the key, the user name and
when it was activated. FSEPocket also checks there at start that your key is still valid. Want it
deleted? Open an issue or contact the author.

**Logs are only sent when you press** *Send latest log.txt to dev* (Setup → Closed beta) and confirm.
The log goes to the developer with your FSEPocket serial key and FSE user name. Your FSE password and
access key are never in it. Received logs are deleted after 90 days.

<sub>**Checks and balances:** a flight saved during an FSE outage is sealed (HMAC-SHA256, per-PC key encrypted for your Windows user) and sanity-checked before it is sent, so an edited file is refused. A flight whose fuel didn't go down is cancelled at arrival, refuelling in flight and MSFS's unlimited fuel are detected, slew is blocked, and engine wear is reported like the official clients.</sub>

**It's careful with what comes back, too.** Replies from servers are read with hardened parsers that
reject malicious content. Your FSE access key is only used when **you** press *Fetch*, so the app
never burns through FSE's request limit behind your back.

## ✈️ Why use it

| | |
|---|---|
| **⛽ Fuel & payload cross-check** | Two scales show at a glance how far the fuel and payload in your aircraft are from FSE's figures: green, amber or red. Slightly off or out of limits before you take off? You get a warning that updates live while you fix it in the aircraft, and disappears once you're in the green. And a flight whose fuel didn't go down is cancelled at arrival. |
| **🗺️ Built-in map** | Airports, VORs with compass roses, US Class B/C/D and restricted areas, FIR boundaries, live weather radar, day/night, job pins and routes, your flown track, FSE landing areas. |
| **📋 Jobs before the flight** | With your FSE access key: your job list, pay and rented aircraft, fetched only when you ask (from Today or Jobs). Reopen FSEPocket within 30 minutes and it's all still there. |
| **🏷️ Alias without editing aircraft.cfg** | FSE doesn't recognise your aircraft or livery? Type the name FSE knows. Remembered per aircraft. |
| **⚖️ Auto fuel & payload, per aircraft** | Great for simple aircraft. For PMDG, Fenix and other complex add-ons, load in their own EFB/MCDU and FSEPocket only reads and compares. |
| **⏱️ Auto start & auto end** | Never lose revenue to a flight you forgot to start or end. Landed and quit to the menu? Still logged. |
| **🧾 Flight receipt** | Route, aircraft, UTC times, fuel in every unit, jobs, estimated pay and rental. |
| **🛡️ FSE maintenance or no internet? Your flight is safe** | Airborne: keep flying. Landed and FSE can't log the flight? FSEPocket saves it and sends it again every minute until FSE is back (maintenance usually takes about 15 minutes). You can close MSFS or load another aircraft meanwhile; the saved flight isn't affected. Closing FSEPocket asks first, with a *Retry now* button. MSFS crashed or closed after you landed, and you forgot to end the flight? It stays saved while FSEPocket is open: press *End*, or start MSFS again, and it's logged. |
| **📣 Banners right in MSFS** | No need to alt-tab: a banner appears over the sim when the flight starts (jobs loaded, jobs left behind), ends and is logged (jobs delivered), is cancelled or not started, isn't logged by FSE (retry), when your rental is running out, and when you start rolling without an FSE flight. With a sound, if you want. |
| **🔧 FSE rules & maintenance** | The rules it watches, plus a countdown to FSE's daily maintenance. |

<p align="center">
  <img src="docs/screenshots/receipt.png" width="220" alt="Flight receipt">
  <img src="docs/screenshots/plane.png" width="250" alt="Plane page: alias, auto fuel and payload">
  <img src="docs/screenshots/setup.png" width="250" alt="Setup">
</p>

## ⚖️ How auto fuel & auto payload work

Both are set **per aircraft** on the Plane page. **Auto fuel is on by default**, except for recognised aircraft with complex fuel systems (PMDG, Fenix and other big add-ons), where it starts off. **Auto payload is off by default.** For complex add-ons, load fuel and payload in their own EFB or MCDU: FSEPocket then only reads what's on board and compares it with FSE.

### Auto payload

When the flight starts, FSE tells FSEPocket the payload for the jobs on board. FSEPocket reads the aircraft's payload stations from MSFS and spreads that weight the way a real load would sit:

1. **Pilot seat** gets the pilot (77 kg, FSE's weight for a pilot or passenger).
2. **Passengers** each get their own seat at 77 kg. The number of passengers comes from your FSE job list. Cabin seats fill first; co-pilot and crew seats are used only once the cabin is full.
3. **Cargo** (mail, freight, anything in kg) goes into the cargo stations, shared equally between them.
4. **More passengers than seats?** The extra weight is shared over the seats, up to **120 kg per seat**. Anything beyond that goes into the cargo stations.

The total loaded always equals FSE's payload. If an aircraft has no cargo or baggage station and the load doesn't fit at 120 kg per seat, it's still loaded so the total matches FSE, and a short notice tells you to check the weights in the aircraft.

**How stations are recognised:** MSFS gives FSEPocket each station's name and current weight, but not its maximum, so stations are sorted by name:

| Station name contains | Used as |
|---|---|
| *Pilot* | the pilot seat |
| *PAX*, *Seat*, *Passenger*, *Row*, *Cabin* | passenger seats |
| *Co-pilot*, *Crew*, *Engineer*, *Observer* | crew seats (filled last) |
| *Baggage*, *Cargo*, *Hold*, *Pod*, *Nose*, *Tail*, *Locker* | cargo |

### Auto fuel

When the flight starts, FSE sends the fuel on board its aircraft. FSEPocket puts that total into the MSFS tanks:

- **Each MSFS tank is matched to one of FSE's tanks** (Center, Left/Right Main, Aux, Tips, External) by its name and size. If an aircraft names its tanks oddly, choose the FSE tank yourself on the Plane page, or mark small system tanks (fuel lines, sumps) as *unused*: those are never touched.
- **Filled the way a pilot would:** left and right wing tanks first and always equally, then other pairs, then a centre tank, extra and external tanks last. Set your own fill order on the Plane page if an aircraft needs it.
- **Tanks FSE's aircraft doesn't have** (for example extra centre tank slots that MSFS shows but the real aircraft isn't fitted with) are left empty.
- **Aircraft that count unusable fuel** are corrected automatically, so the fuel on board matches FSE's figure.
- With auto fuel on, the fuel warning has a **Reset auto fuel** button: if you changed the fuel in the aircraft before takeoff, it loads FSE's fuel again.

### Checking it

Either way, the Today page's fuel and payload scales show how close the aircraft is to FSE's figures, and you're warned before takeoff if something is off.

## 🗺️ The moving map

Your jobs mapped out: pins on every destination, dashed routes from where you are, your aircraft and its track, plus airspace, VORs, live weather radar and airport info with live METAR.

<p align="center"><img src="docs/screenshots/map-features.png" alt="The moving map: job pins and routes, your aircraft and track, airspace, VORs, weather radar, airport info"></p>

## 💾 The console

Tap **Console** and type. It has live weather, airport data, distances and unit conversions, the way a
pilot would have wanted it in 1995. The full list is in `FSEPocket - console commands.txt` in the data
folder, or type `HELP`.

<table>
  <tr>
    <td><img src="docs/screenshots/cmd-metar.png" width="380" alt="METAR and TAF"></td>
    <td><img src="docs/screenshots/cmd-apt.png" width="380" alt="Airport info"></td>
  </tr>
  <tr>
    <td align="center"><code>METAR KSEA</code> · <code>TAF KSEA</code></td>
    <td align="center"><code>APT KBFI</code></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/cmd-dist.png" width="380" alt="Distance and bearing"></td>
    <td><img src="docs/screenshots/cmd-conv.png" width="380" alt="Unit conversions"></td>
  </tr>
  <tr>
    <td align="center"><code>DIST KSEA KPDX</code></td>
    <td align="center"><code>CONV 50 gal kg</code> · <code>CONV 1013 hpa</code></td>
  </tr>
</table>

### 🥚 Easter eggs

The console hides a few surprises. Three hints to get you started:

<img align="right" src="docs/screenshots/cmd-joke.png" width="300" alt="COWSAY Fly safe!">

- 🐄 Some cows have something to say. Give one a message.
- ☕ Ask the console for a hot drink.
- 🎮 Feeling lucky? Try the most famous cheat code from 1986.

…and there are **many more** to discover.

<br clear="right">

## 🔑 Closed beta

FSEPocket is in a **closed beta**: it needs a serial key to run. **[Request a serial key here](../../issues/new?template=serial-request.yml)**.

Your key unlocks FSEPocket right away. The first FSE account you log in with claims it; after that it works on any PC with that account, and you never enter it again, not even after updates.

## 🐞 Found a bug? Have an idea?

**[Open an issue](../../issues/new/choose).** For bugs, please attach `log.txt` from the
`FSEPocket Data and Readme` folder. It contains no passwords.

---

<sub>Independent project, not affiliated with FSEconomy or Microsoft. Map data © OpenStreetMap
contributors · radar © RainViewer · airport data from OurAirports and FSE-Planner · airspace from the
FAA and VAT-Spy.</sub>
