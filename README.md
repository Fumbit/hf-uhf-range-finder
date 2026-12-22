# HF & UHF Range Finder

**By SGT Brandon Palmer**

A real-time tactical RF propagation, HF/UHF range-finding, and air-to-ground communications helper tool built as a standalone browser application.

## Features

- **Real-Time Zulu (UTC) Propagation Map**: Live Zulu clock, solar day/night terminator, greyline twilight corridor, and 24-hour Zulu forecast showing **Peak**, **Usable**, **Marginal**, and **Dead Zone** windows by location.
- **Dual Real-Address & Grid Lock (No Base Auto-Fill)**:
  - Lock any real street address (USA or worldwide via OpenStreetMap Nominatim / Photon), US ZIP code, **MGRS**, **UTM**, **Maidenhead QTH**, or **Lat/Lon** for both your **Starting Location (TX)** and **Target Address (RX)**.
  - Includes one-click **Swap (`⇄`)**, **Zoom TX**, **Zoom Target**, **Fit Both**, and deep map zoom (`1×`–`16×`) with local `50 / 150 / 300 km` range rings.
- **Full Power Output Ladder (`1W` to `1000W`)**:
  - Presets for low-power manpacks (`1W`, `5W`, `10W`, `20W`), vehicle/base amplifiers (`50W`, `150W`, `400W`), and strategic (`1000W`), plus fine logarithmic slider and direct watt entry.
  - Visualizes **160 outward azimuth beams** (`2.25°` spacing) and automatically highlights the top recommended HF/UHF option on the corridor.
- **Air-to-Ground (Planes) Tracking**:
  - Track aircraft by Tracking ID or register custom callsigns.
  - Real-time map adjustments for altitude (dynamically expanding/contracting UHF/VHF radio line-of-sight horizon), heading, speed, waypoints, and HF OTH backup.
- **Operational Helper Tools**:
  - Live Space Weather (`SFI` / `Kp`) controls, Live Window Countdown Timer, **Dial Optimal Now**, and **Copy Comms Brief**.

## Usage

Open `index.html` directly in any modern web browser, or serve the repository via GitHub Pages (`Settings → Pages → Deploy from a branch → main / (root)`).

> **Note on Real-Address Geocoding:** Street-level address lookups use live OpenStreetMap Nominatim / Photon queries when online. Exact WGS84 `MGRS`, `UTM`, `Maidenhead QTH`, `Lat/Lon`, major world cities, and US ZIP prefixes also resolve offline.
