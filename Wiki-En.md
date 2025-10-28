# Pilot Flight Calculator — User Guide (English)

Welcome to the comprehensive wiki for the Pilot Flight Calculator web app. This guide explains every UI element, how the calculations are performed, examples, profile management, settings, troubleshooting, and contribution instructions.

## Table of contents
- Overview
- Quick Start
- UI Walkthrough
  - Header & Settings
  - Profiles
  - Flight Parameters (Inputs)
  - ADI Slider
  - Results Panel
  - Notes
- Units & Conversions
- Calculation Details (Formulas & Steps)
- Examples (worked scenarios)
- Profiles: create / use / delete / persistence
- Settings & Localization
- Accessibility & Mobile behavior
- Troubleshooting & FAQ
- Contributing
- License

---

## Overview
---------
Pilot Flight Calculator is a lightweight browser-based tool for estimating:
- Vertical speed (m/s and ft/min)
- Time to reach target altitude (minutes)
- Horizontal distance traveled while changing altitude (selected units)

It's intended for training, flight simulation, and educational uses. All results are approximate — real flights require additional real-world factors (wind, aircraft type, ATC, procedures).

## Quick Start
-----------
1. Open the page (index.html).
2. Enter your Current Altitude and Target Altitude (ft or m).
3. Enter Speed and select its unit (kts, mph, km/h, m/s).
4. Set ADI Angle using the slider (-15° .. +15°). Negative = descent; positive = climb.
5. Optionally enter Distance to Airport and select its unit (km, mi, nmi) to check if you can reach the airport during descent.
6. Results update automatically.

## UI Walkthrough
--------------
### Header & Settings
- Title and short description at top-left.
- Settings button (gear-like icon) opens a modal containing the Language selector.
- Modal can be opened/closed via:
  - Click settings button (open)
  - Click modal background or close (×) button (close)
  - Press Escape to close
- Modal background blocks page scroll when open.

### ## Profiles
- Profile selector (Custom, Standard Approach, Short Field Landing, Climb Out, and user-created profiles).
- Add profile button creates a new user profile from current fields (you will be prompted for a profile name).
- Delete profile button deletes the currently selected user profile (not available for built-in profiles).
- Profiles persist in localStorage and are restored on next visit.

### Flight Parameters (Inputs)
- Current Altitude (number)
  - Units selectable: ft, m
  - Min: 0 (value validated)
  - Placeholder: "Enter altitude"
- Target Altitude (number)
  - Units selectable: ft, m
  - Min: 0
- Speed (number)
  - Units selectable: kts, mph, km/h, m/s
  - Min: 0 (must be > 0 to calculate vertical/horizontal movement)
  - Placeholder: "Enter speed"
- Distance to Airport (number, optional)
  - Units selectable: km, mi, nmi
  - Min: 0
  - Used only when performing descent check (ADI negative) to verify reachability.

### ADI Slider
- Range: -15 to +15 degrees (integers).
- Visual color gradient (red→yellow→green), thumb shows current value.
- The value is used to split speed vector into vertical and horizontal components.
- ADI value displayed to the right (e.g., "−3 °").

### Results Panel
- Vertical Speed (m/s and ft/min)
- Time to Reach Altitude (minutes)
- Horizontal Distance (in selected airport-distance unit)
- Airport reachability status (if distance entered and ADI indicates descent)
- If required input missing or invalid, an informative empty state is displayed.

### Notes
- Short textual tips explaining ADI sign, approximations, and caveats.

## Units & Conversions
-------------------
### Supported units:
- Altitude: feet (ft), meters (m)
- Speed: knots (kts), miles per hour (mph), kilometers per hour (km/h), meters per second (m/s)
- Distance: kilometers (km), miles (mi), nautical miles (nmi)

### Key conversion factors used by the app:
- Feet to meters: 1 ft = 0.3048 m
- Knots to m/s: 1 kts = 0.514444 m/s
- mph to m/s: 1 mph = 0.44704 m/s
- km/h to m/s: 1 km/h = 0.277778 m/s
- Miles to km: 1 mi = 1.609344 km
- Nautical mile to km: 1 nmi = 1.852 km
- km to miles: 1 km = 0.621371 mi
- km to nautical miles: 1 km = 0.539957 nmi
- m/s to ft/min ≈ 196.85 ft/min (a constant used for display)

## Calculation Details (Formulas & Steps)
--------------------------------------
All inputs are normalized to metric (meters, m/s, kilometers) before calculation.

1. Normalize altitudes to meters:
   - currentAltM = convertToMeters(currentAlt, currentAltUnit)
   - targetAltM = convertToMeters(targetAlt, targetAltUnit)

2. Normalize speed to meters per second:
   - speedMps = convertToMps(speed, speedUnit)

3. ADI angle (angle) in degrees is used to split the velocity vector:
   - angleRad = angle × π / 180

4. Altitude difference:
   - altDiff = |targetAltM − currentAltM| (m)

5. Vertical speed (m/s) from the ADI angle:
   - verticalSpeedMps = speedMps × sin(angleRad)
   - verticalSpeedFpm = verticalSpeedMps × 196.85 (ft/min approximately)

   Note: If ADI = 0 or speed = 0 → verticalSpeedMps ≈ 0 → "No vertical movement" message shown.

6. Time to reach (minutes):
   - timeSeconds = altDiff / |verticalSpeedMps| (s)
   - timeMinutes = timeSeconds / 60

7. Horizontal component of speed:
   - horizontalSpeedMps = speedMps × cos(angleRad)

8. Horizontal distance covered during the vertical transition:
   - horizontalDistanceMeters = horizontalSpeedMps × timeSeconds
   - distanceKm = horizontalDistanceMeters / 1000

9. Airport reachability (only for descent ADI < 0 and when airport distance provided):
   - airportDistanceKm = convertDistanceToKm(airportDistance, airportDistanceUnit)
   - canReach = (distanceKm <= airportDistanceKm)
   - Result badge shows ✅ if canReach, ❌ otherwise.

### Edge cases & validation rules:
- Inputs must be valid numbers; negative altitudes or distances trigger "Invalid input" messages.
- ADI slider limited to −15 .. +15 degrees.
- If verticalSpeedMps very close to zero (abs < 0.001), the app treats it as no vertical movement.
- If insufficient inputs (empty fields), the empty state prompts to fill fields.

## Examples (worked scenarios)
---------------------------
### Example 1 — Descent scenario
- Current Altitude: 5000 ft
- Target Altitude: 1500 ft
- Speed: 120 kts
- ADI Angle: −3°
- Distance to Airport: 20 nmi (optional check)

### Step-by-step:
1. currentAltM = 5000 × 0.3048 = 1524.0 m
2. targetAltM = 1500 × 0.3048 = 457.2 m
3. altDiff = |457.2 − 1524.0| = 1066.8 m
4. speedMps = 120 × 0.514444 ≈ 61.7333 m/s
5. angleRad = −3 × π/180 ≈ −0.05236 rad
6. verticalSpeedMps = 61.7333 × sin(−0.05236) ≈ −3.228 m/s
7. verticalSpeedFpm ≈ −3.228 × 196.85 ≈ −635 ft/min
8. timeSeconds = 1066.8 / 3.228 ≈ 330.43 s → timeMinutes ≈ 5.51 min
9. horizontalSpeedMps = 61.7333 × cos(−0.05236) ≈ 61.659 m/s
10. horizontalDistanceMeters = 61.659 × 330.43 ≈ 20370 m → distanceKm ≈ 20.37 km
11. Convert distance to nmi: ≈ 20.37 × 0.539957 ≈ 11.00 nmi
12. Compare with airportDistance 20 nmi → canReach = true

### Example 2 — Climb scenario
- ADI angle positive, airport reachability not checked (reachability only considered for descent in current UI logic).

## Profiles: create / use / delete / persistence
--------------------------------------------
### Built-in profiles:
- custom — empty template for manual edits (cannot be deleted)
- approach — preset descent profile (ADI: −3°)
- short-field — preset (ADI: −4°)
- climb-out — preset climb profile (ADI: +10°)

### User profiles:
- Create: Click Add profile → enter a name → a new profile ID is generated (slugified version of the name). The profile stores current input field values.
- Delete: Select a user profile and click Delete profile. Built-in profiles cannot be deleted.
- Profiles are stored in localStorage under key `pilot_profiles`. The last profile is stored under `pilot_last_profile`.
- Profiles are available between sessions (persisted in browser).

### Important profile rules:
- If a name would collide with a built-in profile ID, creation is blocked.
- IDs are slugified and deduplicated by appending -2, -3 as needed.

## Settings & Localization
-----------------------
### Language selector available from Settings modal. Supported languages:
- English (en)
- Russian (ru)
- Spanish (es)
- German (de)

### When you change language:
- UI labels, placeholders, notes, and the settings label update immediately.
- Preference saved under `pilot_lang` in localStorage.
- A `languageChanged` custom event is dispatched for other components.

## Accessibility & Mobile behavior
-------------------------------
- Layout is responsive (two-column on desktop, single column on smaller screens).
- Keyboard:
  - Escape closes the modal.
  - Slider and form fields accept standard keyboard interactions.
- Inputs have placeholder texts and focus styles for accessibility.
- All actions are usable with keyboard and on mobile touch.

## Troubleshooting & FAQ
---------------------
Q: Why do I see "Fill in all fields"?
A: Required fields are missing or invalid. Ensure current altitude, target altitude and speed are valid numbers and ADI slider has a numeric value.

Q: I entered a negative altitude/distance and got "Invalid input".
A: Negative values are not allowed. Ensure altitudes and distances are ≥ 0.

Q: Why is "No vertical movement" displayed?
A: ADI angle is 0° (or extremely close), or speed is 0 → vertical component is nearly zero. Set a non-zero ADI or speed.

Q: Why is airport reachability only shown for ADI negative?
A: The built-in logic only checks reachability for descent cases. If ADI indicates climb, reachability to airport during descent is irrelevant.

Q: Where are profiles stored?
A: In your browser localStorage under `pilot_profiles` (object) and `pilot_last_profile` (string).

Q: Can I export/import profiles?
A: There is no built-in export/import UI. As a workaround you can copy the JSON from localStorage via browser DevTools and re-insert it on another machine.

### Known limitations
- Calculations assume straight-line constant-speed flight and constant ADI angle; real-world dynamics (flaps, thrust changes, wind, ATC vectors) are not modeled.
- The app does not simulate aircraft performance, energy limits, or stall/safety envelopes.
- Airport reachability logic uses straight-line ground distance estimate only.

## Contributing
------------
### Contributions are welcome. Steps:
1. Fork the repository.
2. Create a new branch for your change.
3. Make changes (code, translations, docs).
4. Open a pull request describing your changes.

### Development tips
- Code is modular:
  - js/calculator.js — core calculations and UI result rendering
  - js/i18n.js — translations and language switching
  - js/profiles.js — built-in & user profiles, storage
  - js/main.js — app initialization, event wiring
  - css/* — styling & animations
- Tests: no automated tests bundled; check changes manually in a browser.

## Contact & Support
-----------------
Open an issue on the repository for bugs, enhancement requests, or questions.

## License
-------
MIT License — see repository README for details.

## Changelog (high level)
----------------------
- Version 28: UI improvements, performance tweaks, multi-language support, profiles persistence, and better animations.

---

### ## Appendix: Developer references (important constants & function names)
- convertToMeters(value, unit)
- convertToMps(value, unit)
- convertDistanceToKm(value, unit)
- convertKmToUnit(km, unit)
- calculate() — debounced main calculation
- localStorage keys: pilot_lang, pilot_profiles, pilot_last_profile
