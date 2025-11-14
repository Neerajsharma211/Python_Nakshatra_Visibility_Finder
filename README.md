# Nakshatra Visibility Finder

Nakshatra Visibility Finder is a Python-based desktop application that calculates the real-time visibility of Vedic Nakshatras using the user's current geographic location. The tool uses astronomical calculations to determine altitude, azimuth, and direction for each nakshatra and displays visibility status through a simple Tkinter GUI.

---

## Features

- Automatic location detection using IP address
- Calculates Altitude and Azimuth using AstroPy
- Determines visibility direction (North, East, South, West)
- Tkinter-based graphical interface
- SQLite database containing RA/DEC and image paths
- Displays star image for each visible nakshatra
- Plots a bar graph of altitudes of visible nakshatras
- Works on Windows, Linux, and macOS

---

## How It Works

1. The application detects your latitude and longitude with `geocoder.ip("me")`.
2. RA (Right Ascension) and DEC (Declination) values of each nakshatra are fetched from the `nakshatras.db` SQLite database.
3. AstroPy's `SkyCoord`, `AltAz`, `Time`, and `EarthLocation` classes are used to compute altitude and azimuth.
4. If altitude > 0°, the nakshatra is considered visible.
5. A popup window shows:
   - Visibility status
   - Altitude and Azimuth
   - Direction
   - Star image (if available)
6. A Matplotlib bar graph displays all currently visible nakshatras.

---



