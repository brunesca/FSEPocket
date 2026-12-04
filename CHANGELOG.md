# FSEPocket 2000 — changelog

The newest version is on the [Releases](../../releases) page. FSEPocket updates itself when it starts.

## v0.28.1

- **Alias remembered per add-on.** Once FSE accepts an alias, every other livery and variant of that add-on uses it automatically. Aliases FSE rejects are never carried over.
- **Fenix A319 recognised**, with the same tanks and fill order as the Fenix A320.
- **Small aircraft seat passengers in the back first.** In 4-seaters, the rear seats fill before the front seat beside the pilot.
- **New FSE rule explained.** Setup → FSE rules now explains that when your fuel burn is far below the model's rate, FSE charges its own figure (its gal/h × engine time) instead of the fuel you used.
- **FSE rules page easier to read.** Larger text that fits the page without scrolling.
- **Setup tabs reordered:** FSE rules, Fuel weights, Settings, Closed beta.
- **FSE fuel in your aircraft's units.** The FSE fuel line on the Jobs page, the "Tanks full" notice and the flight receipt now give kg and lb at the aircraft's own fuel weight, so they match its EFB, with pounds first for jets.
- Fixes to the Jobs page fuel line, the receipt and the "Tanks full" notice.

## v0.28

- **Fuel in the right unit for each aircraft.** Jet aircraft (Jet A) now show fuel in pounds, the way their EFB and FMS take it; avgas aircraft (100LL) show US gallons, the way light aircraft are fuelled. The fuel row shows the fuel type and unit ("Jet A, by lb" or "100LL, by USG"), with litres and kg alongside. Pounds and kg use the aircraft's own fuel weight, so they match its EFB/ECAM.
- **Fuel types built in.** FSEPocket knows the fuel type of all 408 FSE aircraft models, airplanes and helicopters alike, with no data feed key needed. Jet helicopters use pounds too. An aircraft FSE doesn't list takes its fuel type from MSFS, else falls back to US gallons.
- **New Setup → Fuel weights tab.** Explains why FSE's fixed fuel weight (5.92 lb / 2.69 kg per US gallon) and MSFS's real fuel weights differ, and lets you choose: *Auto* (recommended), or *Manual* with lb / kg or USG for jet and avgas aircraft. You can also set each aircraft type on its own, and it's remembered.
- **After takeoff in your units.** "Took off with…" shows fuel in the aircraft's unit, and payload in kg and lb, with the difference in both.
- **Big add-ons recognised.** FSEPocket recognises complex airliners and tells you to set fuel and payload through the aircraft's EFB/tablet: Fenix A320/A321 (with the number of ACTs fitted), the default A320neo, PMDG 737, 777 and DC-6, iFly 737 MAX, iniBuilds A300/A310/A320/A330/A340/A350/A380, L-1011 TriStar and Global Jet, FlightSimLabs, FlyByWire A32NX and A380X, FSS 727 and E-Jets, Just Flight Avro RJ / 146 and Fokker F28/F70/F100, Aerosoft A340-600 and CRJ, TFDi MD-11, Synaptic Simulations A220, Leonardo MD-82 Maddog, Captain Sim and the DC Designs Concorde. You can still turn auto fuel and auto payload on for them, though results may vary.
- **Override: edit the tanks.** For a recognised aircraft the tank list is hidden; turn on *Override* to edit the tanks and fill order and use auto fuel. The Fenix and the default A320neo come with their real fill order ready.
- **Auto fuel on, auto payload off by default.** New aircraft start with auto fuel on, except recognised aircraft with complex fuel systems. Auto payload starts off. Aircraft you've already set up keep your choice.
- **Tank order "off".** Leave a tank empty: its fuel still counts towards the total.
- **Extra centre tanks (ACTs).** The Fenix's ACTs are detected and filled last, and take the fuel that doesn't fit in the main tanks.
- **Smarter auto payload for airliners.** Passengers fill cabin zones by rows (Fenix OA/OB/OC, default A320neo forward/middle/rear), cargo holds load rear first and bulk last, and galley, water, waste and ACT stations are never touched.
- **Auto payload failed?** If the aircraft's own system keeps resetting the payload, FSEPocket tries again, then says so clearly (on the Fenix: open Mass & Balance on the tablet and press *Reset all* first).
- **Clearer fuel/payload warning.** Fuel and payload scales in the window, every figure in lb, kg and litres or gallons, the load FSE expects ("3 passengers + 385 kg cargo, plus the pilot"), and a live "Reading the aircraft…" indicator.
- **Map: ownship line shows track.** The line ahead of the aircraft now shows ground track instead of heading; the aircraft symbol still shows heading.
- **Fetch from FSE.** The data feed limits message shows how many requests you've used in the last 6 hours, and has a *Cancel* button.
- **Auto end without a parking brake signal.** Aircraft that never report their parking brake (such as the Fenix) now end the flight once stopped with all engines shut down.
- **Reset auto fuel** now closes the warning while FSE's fuel loads; it only comes back, after 2 seconds, if the fuel is still off.
- **Setup tabs reordered:** FSE rules, Settings, Fuel weights, Closed beta.
- **About 6 MB smaller.** Unused Windows translation files are no longer bundled; names in any language still display.
- Fixes to auto end, the start fuel after refuelling before takeoff, auto fuel, auto payload, the fuel/payload warning, the Console scrolling, the Plane page tank list and the Setup page links to its tabs.

## v0.27

- **Landed back where you started?** FSEPocket asks before ending the flight: *End flight*, *Continue flight* or *Cancel*. *Continue flight* turns auto end off until you take off again (shown on Setup); end the flight with *End* on the Today page.
- **Fuel check after starting in the air.** Start the flight in the air and the fuel is still compared with FSE, with the same warning as on the ground.
- **Reset auto fuel.** With auto fuel on, the fuel warning has a *Reset auto fuel* button that loads FSE's fuel into the aircraft again.
- **The warning comes back.** Overriding a payload warning no longer hides a later fuel problem: change the fuel after the start and the warning shows again. Payload-only overrides no longer need the tick box.
- Fixes to the fuel/payload checks and clearer messages.

## v0.26.2

- **Jobs page tidied after landing.** As soon as FSE logs your flight, the delivered jobs leave the Jobs page.
- Fixes after landing.

## v0.26.1

- **Map airspace everywhere.** All US airspace now downloads once (about 0.35 MB) and is kept, so it shows wherever you look on the map, even when the FAA's own service is busy. FSEPocket checks for newer airspace every 28 days.
- Fixes to the update window.

## v0.26

- **Send your log to the developer.** Setup → Closed beta has a *Send latest log.txt to dev* button, for when you've reported a bug and the developer asks for your log. Your FSE password and access key are never included.
- **Console history.** On the Console page, the up and down arrows bring back the commands you typed earlier.
- Clearer wording on the Closed beta tab.

## v0.25

- **FSE's own fuel figure explained.** When FSE logs a flight with its own fuel calculation instead of what you burned in MSFS, FSEPocket tells you both figures and why they differ.
- **Speed check explained.** When FSE refuses a flight because the average speed was too high, FSEPocket says so and how to cancel it, instead of offering a Retry that can't work.
- **Quieter after landing.** The receipt and after-landing notices no longer stay on top of MSFS or take the keyboard while you taxi.
- The log now shows which simulator is connected (MSFS 2020 or 2024) and the highest sim rate used.

## v0.24

- **Shorter keys.** Keys now look like `FSEP-XXXXXX-XXXXXX-XXXXXX-XXXXXX`. The key you already have keeps working.
- **Closed beta tab on Setup.** Shows your key and the FSE account it's linked to. *Deactivate this PC* removes the key from this PC; you enter it again on the next start.
- **Official copy check for every version.** If FSEPocket's program file was changed by someone, it warns you when it starts.
- Fixes to key activation.

## v0.23

- **Pay on the receipt without fetching again.** FSEPocket remembers the pay of every job it fetched in the last 7 days, and the receipt uses it when the flight's jobs are exactly the same.

## v0.22.8

- Fixes to auto fuel and auto payload after switching aircraft in MSFS: nothing from the previous aircraft carries over, and loading waits until the new aircraft's tanks and seats have all been read.

## v0.22.7

- **Fuel and payload watched until takeoff.** Change them after the warning cleared and the warning comes back.
- **Auto fuel or payload switched on after the start?** FSEPocket offers to load FSE's figures right away (on the ground only). The switches lock once you've taken off.
- **"Tanks full" notice** when FSE has more fuel than your aircraft holds, with how much didn't fit.
- Fixes: auto fuel no longer fills tank slots your aircraft doesn't have (such as extra centre tanks on an A321 without them), FSE data from your previous aircraft is cleared when you switch aircraft, and other fuel fixes.

## v0.22.6

- Fixed FSS Boeing 727 auto fuel loading to be consistent with real fuel loading procedures, as per the add-on's own EFB.
- **Better receipt pictures:** sharper, with file sizes around 10 KB.
- Cosmetic changes: the spinning vintage Mac OS beach ball now shows up more often.
- Fixes to the timings of fuel and payload checks right after the start.

## v0.22.5

- **Fuel in every unit.** Under the fuel scale on the Today page: what's on board and what FSE has, in litres, kg and lb.
- **The map finds your aircraft.** When MSFS loads you into a flight, the map centres on your aircraft and follows it.
- **Sharper text** at in-between window sizes.
- **Small updates from here on.** Updates after this one download only what changed.
- Fixes to the fuel and payload check right after the start.

## v0.22.4

- **Much smaller updates.** From the next version on, FSEPocket downloads only what changed (usually well under 1 MB instead of about 70 MB). The rebuilt program is checked against the release signature exactly like a full download; if anything doesn't match, it simply downloads the full version.
- **Clearer fuel & payload prompts.** New, more consistent wording on the fuel and payload warnings, including when you may be overcharged for fuel on landing.
- Fixes to fuel margins, rounding issues and other fuel checks.

## v0.22

- **New fuel & payload scales.** The Today page has a cleaner layout: the checklist, then two linear scales showing how far your fuel and payload are from FSE's figures (green within a few percent, amber, red beyond), then the flight. The Jobs page shows the same scales in a compact form.
- **The fuel/payload warning updates live.** Fix the fuel or payload in the aircraft while the warning is open: it turns from red to amber (and lets the flight start), and closes itself once you're in the green.
- **Fetch from FSE on the Today page.** After fetching, FSE's figures show even before MSFS is loaded. The first fetch explains FSE's data feed limits once.
- **Fetched data survives a restart.** Reopen FSEPocket within 30 minutes and your jobs and rental are still there, without using another fetch.
- **Start whenever you like.** *Start flight* works at any time no flight is running: parked, taxiing, or in the air overhead the airfield long after takeoff, like the official clients. Auto fuel and payload apply in the air too.
- **A cancelled flight keeps its data.** Cancel to fix something and the rented aircraft, jobs, fuel and payload are still there for the next start.
- **Smoother ownship** on the map, same Garmin look, with a centre dot.
- Fixes related to flights left open on FSE (now explained, with an offer to cancel them, and turning off mid-flight cancels the flight first), job pay not showing during a flight, cargo names in other alphabets, and the flight buttons reacting to keys meant for the sim.

## v0.21.3.1

- **Official-build check.** On start, FSEPocket checks itself against the signature published on GitHub. If the program file was changed by someone (for example repackaged with malware or a cheat), it warns you not to enter your FSE password and points you to the official download.
- **Extra password safety.** Your FSE password and access key are now blanked out (***) in anything written to the log or an error report, as a safety net.

## v0.21.3

- **Faster map with FIR boundaries on.** FIR and ARTCC lines are prepared once per zoom level instead of on every redraw, so panning stays smooth.
- **Jobs page opens the right tab:** Loaded if you have jobs on board, otherwise Elsewhere, otherwise Not boarding.
- **Easier to read job list:** larger text, more space between rows, and long cargo names wrap instead of being cut off.

## v0.21.2

- **Choose how many receipt pictures to keep:** Setup → Receipts, a number from 0 to 100 (default 25; 0 keeps none). The oldest are removed first; there is no time limit any more.
- *Open folder* link to see your saved receipts.

## v0.21.1

- **Locked settings.** Your settings, aircraft settings and the fetch counter are stored in FSEPocket's own format too; an edited file is detected and reset. Existing settings are converted automatically and your login is kept.
- **Receipt pictures.** Every flight receipt is also saved as a tiny picture in the `Receipts` folder (kept for 365 days).
- **Tidier data folder.** All map data (airports, navaids, airspace, map tiles) now lives in its own `Map data` folder; existing files are moved there automatically.

## v0.21

- **Locked databases.** Downloaded data (airports, runways, navaids, FSE airports, aircraft configs, airspace) is stored in FSEPocket's own `.fsp` format: not editable in Notepad or Excel, and an edited or damaged file is detected, deleted and downloaded again.
- **Clean updates.** The first start of a new version rebuilds every generated file (databases, map cache, readme). Your logins, settings, aircraft settings and any flight waiting to be logged are kept.

## v0.20.3

- New app icon: a pixel-art iPAQ.
- All input boxes (login, access key, plane title and alias) look the same.
- Console: long lines wrap neatly under the explanation.

## v0.20.2

- **Saved flights are tamper-proofed.** A flight saved during an FSE outage carries a cryptographic seal and is sanity-checked before it is sent; an edited or impossible file is refused and can only be discarded.
- The update window shows how much is downloaded, how much is left and the time remaining.

## v0.20.1

- **Never lose a flight to FSE maintenance or a dropped internet connection.** If FSE can't log your flight when you land, FSEPocket saves it and sends it again every minute until FSE is back (maintenance usually takes about 15 minutes). A banner over MSFS asks you to be patient.
- You can close MSFS, or load another aircraft at another airport, while it waits.
- Closing FSEPocket with a flight waiting asks first: *Retry now*, *Keep waiting* or *Close and discard*.
- After a crash, the saved flight is picked up and sent on the next start.

## v0.20

- **Fuel & payload check:** fuel or payload loaded by hand is checked right before the flight starts. Slightly off: a warning that never holds anything up. Out of limits: the flight only starts after you *Override*. A banner over MSFS points you to FSEPocket and the app comes to the front; takeoff is the deadline.
- **Back to the MSFS main menu:** the flight is cancelled, or ended and logged if you had landed and stopped. The ESC pause menu no longer affects your flight.
- **FSE maintenance:** when FSE is unavailable, a note on Today explains it's probably the daily maintenance (about 15 minutes) and links to the Rules.
- **Fetch from FSE** on Today, with a hint when the access key is missing. Fuel & payload gauges also on the Jobs page.
- **Always on top:** small lock on the device, top right.
- Fixed: after cancelling at the fuel/payload prompt, rolling again restarts the flight. *Cancel flight* is greyed out when no flight is running.

## v0.19.1

- Smaller aircraft symbol on the map.

## v0.19

- The banner over MSFS says how many jobs were loaded and how many were left behind when the flight starts, and how many were delivered when it ends.

## v0.18

- **Automatic updates.** FSEPocket updates itself when it starts; updates are signed and anything not signed by the author is refused. Logins, access key and aircraft settings are kept.
- **Engine wear reported to FSE** like the official clients (cylinder-head temperature changes, rich mixture above 1,000 ft, piston engines only), plus day/night.
- **Fuel and payload cross-check before takeoff**, and a flight whose fuel didn't go down since takeoff is cancelled at arrival.
- Today gauges are live as soon as you fetch your jobs and rented aircraft.
- GNS 430-style aircraft symbol on the map.
- New name: FSEPocket. The data folder is "FSEPocket Data and Readme" (the old one is renamed automatically).
