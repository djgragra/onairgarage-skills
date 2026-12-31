# Changelog - dead-air-watchdog-guide

## 26.12.2 - 2026-12-31
- Follows app 26.12.5: the email error says what to change when port and TLS do not match. Status: to validate.

## 26.12.1 - 2026-12-22
- Follows app 26.12.4: the closing message has a `Don't show this message again` tick and Settings, General has a switch for it. Status: to validate.

## Unreleased - 2026-12-09
- Follows app 26.12.2: in the wall display, by station, a click puts one station in focus (only its streams, a bar with `← All stations`, the others as chips), it ends by itself after a time (setting) or when another station goes into dead air. Status: to validate.
- Follows app 26.12.1: the Windows engine no longer needs the Visual C++ Redistributable (26.11.4 to 26.11.7 showed every input offline on a PC without it), and the banner explains a missing library. Status: to validate.
- Follows app 26.11.7: `Start with the computer` now works on Linux (the app writes the autostart entry itself) and there is a `.deb` package next to the AppImage. Status: to validate.
- Follows app 26.11.6: the alarm sound that calms down by itself, silencing it from the tray, a key combination or Telegram, and the clearer "repeat the message" field. Status: to validate.
- Follows app 26.11.5: SNMP devices as inputs (address, community, OID, normal values, names of the values, traps), the DEVA DB8000 preset, and the usual problems (does not answer, empty community, traps, one mail per alert). Status: to validate.
- Follows app 26.11.3: the optional song title (now playing) of a stream on the tiles. Status: to validate.
- Follows app 26.11.4: the new native audio engine (Linux `libasound2`, restart by itself, no more browser limits, settings kept after the update), stations, and alerts for each input (on, off, indicator). Status: to validate.

## 26.10.2 - 2026-10-29
- First version, from the 26.10.11 manual. Status: to validate.
