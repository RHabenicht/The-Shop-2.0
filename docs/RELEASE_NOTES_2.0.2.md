# The Shop 2.0 — Version 2.0.2

Release candidate. Not approved for publication until native Windows verification and maintainer authorization.

## Changes since 2.0.1

The published *Rigger 3 Revised* vehicle reference catalog has three corrections from the official *Rigger 3 to Rigger 3 Revised Conversion Guide* (October 1, 2003):

- Volkswagen Superkombi III pickup cargo: 42 CF (conversion guide p. 171; vehicle entry p. 172).
- GM-Nissan Spotter Handling: 3 (conversion guide p. 176).
- Artemis Industries Nightglider Economy: 0.75 km/PF (conversion guide p. 181). The earlier contradictory unit note has been removed.

The corrections apply to the read-only published vehicle catalog. No new website-only vehicle, equipment, modifications or alternate calculations have been imported. The Shop's construction rules remain based on *Rigger 3 Revised*. Its native JSON save format and legacy Shop v1.40 `.shp` import are unchanged.

The credited six-second workshop splash, the cyberpunk garage application/installer icon, and the existing Windows per-user installation identity remain in place.

## Build and verification

The Windows workflow must pass the printed-rules audit, desktop smoke tests, x64 publish, Inno Setup compilation, installation/startup/repair/uninstall and saved-design preservation against this exact candidate before publication. The tested installer ZIP includes the native Windows installer test report and SHA-256 checksum. Do not substitute the public 2.0.1 installer or claim that it includes these corrections.

The build runs on Windows 10/11 x64 with its .NET desktop runtime bundled. Updated by NightLife with James Ojaste's permission. Original program by James Ojaste. Tested by Spoon.
