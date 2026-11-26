FAISAL CNC LASER CALCULATOR — GitHub Pages update

FILES IN THIS PACKAGE
- index.html: calculator interface and calculations
- sw.js: offline/PWA service worker
- manifest.json: installable app metadata

IMPORTANT
1. Before replacing files, download a ZIP backup of your existing GitHub repository.
2. Upload/replace these three files in the ROOT of:
   https://github.com/faizicheta-glitch/sheet-weight-calculator
3. Do NOT delete the existing icons folder. The manifest and service worker still use:
   icons/icon-192.png
   icons/icon-512.png
4. GitHub Pages should remain configured for Deploy from branch: main / (root).
5. After commit, wait for Pages deployment, then open:
   https://faizicheta-glitch.github.io/sheet-weight-calculator/

INSTALL / UPDATE
- Android Chrome: open the URL, browser menu (⋮), choose Install app or Add to Home screen.
- Windows Chrome/Edge: open the URL; use the install icon in the address bar or browser menu > Install page as app.
- For an update, close the installed app/browser tab, reopen the site online, and refresh. If an old version persists, clear this site's cached data/service worker from browser site settings, then reopen online.

CALCULATION NOTES
- Existing steel factors retained exactly:
  MS 0.7293; SS304 0.7432; SS316 0.7432; SS430 0.7154.
- Added approximate density factors:
  Aluminum 0.2508; Copper 0.8320. Verify against actual alloy/grade if high precision is required.
- Existing weight formula retained: thickness(mm) × material factor × area(ft²) = kg per ft²; multiply by entered area and quantity.
- Width × height converts selected units to square feet.
- CorelDRAW net area (ft²) is distinct from total curve length (m). Area is used for weight/material estimate; curve length is used for cutting time/cost.
- Cutting time = total length(m) / speed(m/min). No piercing-time adjustment is included.
- Hourly cutting method = cutting hours × calculated machine operating cost/hour.
- Per-meter method = total cutting length × manually entered per-meter charge.
- Profit percentage is applied to material + cutting + other charges.
- Settings and saved speed table are stored in browser localStorage on that device. They do not automatically sync to another phone/computer.

DEFAULT MACHINE COST VALUES LOADED
- Monthly fixed expenses: Rs 334,666.67
- Monthly actual cutting hours: 156
- Electricity: Rs 300/hour
- Gas: Rs 60/hour
- Calculated operating cost: Rs 2,505.30/hour
These values are editable in the Settings section. Confirm that the fixed monthly expense figure includes the intended items and does not double-count electricity or gas.
