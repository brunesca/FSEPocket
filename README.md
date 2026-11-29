# FSEPocket 2000

**An FSEconomy client for Microsoft Flight Simulator 2024 — dressed up as a 2003 Pocket PC.**

It does the job of the official FSE clients (starts and ends your flights on FSE, reports your fuel,
watches the FSE rules) and adds a pre-flight checklist, a moving map, your job list, a DOS console and
a paper receipt when your flight is logged.

<p align="center">
  <img src="docs/screenshots/today.png" width="260" alt="Today page: pre-flight checklist">
  <img src="docs/screenshots/map.png" width="260" alt="Moving map with airports, VORs and airspace">
  <img src="docs/screenshots/console.png" width="260" alt="DOS-style console">
</p>

## Download

**[⬇ Download the latest FSEPocket.exe](../../releases/latest)**

1. Put `FSEPocket.exe` in its own folder, for example `C:\FSEPocket\`.
2. Start MSFS 2024, then FSEPocket. Nothing to install.
3. On the **Setup** page, log in with your FSE user name and password.

The first time, Windows may say *"Windows protected your PC"* because the exe isn't code-signed yet:
click **More info → Run anyway**.

**It updates itself.** Every time FSEPocket starts, it checks for a new version and installs it in a
few seconds. Your logins, access key and aircraft settings are kept. Updates are cryptographically
signed: FSEPocket refuses any download that isn't signed by the author.

Not tested with MSFS 2020.

## Why use it

- **Fuel cross-check.** Compares the fuel in your aircraft with what FSE has on record, before you
  take off, not on the bill.
- **Built-in map.** Airports, VORs with compass roses, US Class B/C/D and restricted areas, FIR
  boundaries, live weather radar, day/night, your job pins and routes, the flown track and FSE's
  landing areas.
- **Your jobs before the flight.** With your FSE access key it loads your job list and rented aircraft,
  only when you press the button (FSE limits personal keys).
- **Alias without editing aircraft.cfg.** FSE doesn't recognise your aircraft or livery? Type the name
  FSE knows. Applies immediately, remembered per aircraft.
- **Auto fuel and payload, per aircraft — or not.** Fine for simple aircraft; for PMDG, Fenix and other
  complex add-ons, load in their own EFB/MCDU and FSEPocket only reads and compares. Off by default.
- **Auto start and auto end.** Never lose revenue to a flight you forgot to start or end. Landed and
  went straight to the MSFS menu? Still logged.
- **Flight receipt.** Route, aircraft, UTC times, fuel in every unit, jobs, estimated pay and rental.
- **FSE rules and maintenance.** The rules it watches, and a countdown to FSE's daily maintenance.

<p align="center">
  <img src="docs/screenshots/receipt.png" width="230" alt="Flight receipt">
  <img src="docs/screenshots/setup.png" width="260" alt="Setup page">
</p>

## Your data

Everything FSEPocket keeps is in the **`FSEPocket Data and Readme`** folder next to the exe: settings,
aircraft profiles, the log and downloaded map data. Your FSE password and access key are stored
encrypted for your Windows user and are only ever sent to fseconomy.net, over HTTPS. Delete the folder
to forget everything.

## Found a bug? Have an idea?

**[Open an issue](../../issues/new/choose)**. For bugs, please attach `log.txt` from the
`FSEPocket Data and Readme` folder (it contains no passwords).

---

FSEPocket 2000 is made by Tomás Mateus. It is an independent project, not affiliated with FSEconomy or
Microsoft. Map data © OpenStreetMap contributors; radar © RainViewer; airport data from OurAirports and
FSE-Planner; airspace from the FAA and VAT-Spy.
