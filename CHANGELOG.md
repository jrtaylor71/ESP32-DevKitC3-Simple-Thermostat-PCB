<!-- SPDX-License-Identifier: CC-BY-NC-SA-4.0 -->
# Changelog

All notable firmware changes are documented in this file.

## Versioning Policy
- Version format is `major.minor.patch3` using `x.x.xxx`.
- All version changes require explicit user approval before updating any version number.
- For bug fixes, cleanup, UI tweaks, small behavior changes, and routine maintenance, increment only the last three digits.
- Example: `1.5.002` -> `1.5.003` -> `1.5.004`.
- Increase the middle digit and reset the last three digits to `000` for larger feature releases, grouped functional additions, or meaningful user-facing capability changes.
- Increase the first digit only for rare major platform, architecture, or compatibility shifts that justify a major release boundary.
- When in doubt, use the smallest possible version bump and default to incrementing the last three digits.
- Do not change `sw_version`, changelog version headers, or release labels unless the user has approved that specific version change.

## [Unreleased]

## [2.0.002] - 2026-12-06
- The web Settings tab now loads the thermostat's current settings from the new `/settings.json` endpoint each time it is opened, so changes made on the touch screen, in Home Assistant, or over MQTT appear without reloading the page. Unsaved edits in the form are kept when switching tabs. After saving, the page opens fresh on the Settings tab instead of reloading, which could restore old typed values in some browsers.
- Fixed the `/humidity` endpoint always reading the AHT20 directly; it now returns the same calibrated, filtered humidity the thermostat uses (HTTP 503 until the first valid reading).
- The room temperature offset is now stored in the thermostat's selected unit (°F or °C) instead of always in °C, and is converted when the unit is changed. The default is -2.0 in the selected unit. Existing saved offsets are not converted: the saved number is now read in the selected unit.

## [2.0.001] - 2026-11-27
- First release of the 2.0 native Home Assistant integration; includes all 2.0.000 development changes below.
- Fixed the room temperature offset: raw Celsius readings are now smoothed before the offset and unit conversion are applied, so offset or unit changes take effect immediately and are not blended into the filter.
- Removed the fabricated 72° startup temperature; the room temperature stays unavailable until the first valid sensor reading.
- Added a 30-second sustained-demand delay before temperature-driven heating or cooling starts in Heat, Cool, and Auto, so brief drafts do not start a cycle. Stops, safety shutdowns, and humidity-driven cooling remain immediate.
- Prefixed organized firmware file names with `esp32-s3-`.

## [2.0.000] - Development (not released separately)
- Started native Home Assistant integration (local JSON API, mDNS discovery, and custom integration) as an alternative to MQTT.
- Added a token-protected local API (`/api/v1`) with live Server-Sent Events updates and `_esp32thermostat._tcp` mDNS discovery, disabled by default and controlled from the web settings page or the touch screen (System Info > HA API).
- Added the `esp32_thermostat` Home Assistant custom integration (HACS-installable) with climate, sensor, switch, number, and button entities plus schedule services.
- Exposed HVAC hardware, backup heat, hydronic, EU humidity, shower mode, sensor offsets, temperature unit, region, and time zone settings through the local API and Home Assistant, with conflicting relay combinations rejected instead of silently changed.
- Added Heat, Cool and Auto setpoint entities to Home Assistant and the card, so every mode's setpoint can be changed regardless of the active mode.
- Fixed the temperature offset being labeled °F on the web page while stored in °C; the offset is now shown and entered in the thermostat's unit on the web page and in Home Assistant.
- Changing the temperature unit through the local API now converts setpoints, schedule temperatures, and temperature-difference settings to the new unit.
- Added outdoor weather sensors to the Home Assistant integration and a bundled `custom:esp32-thermostat-card` dashboard card with a temperature dial, mode/fan/shower controls, live status, schedule status/resume, and a weekly schedule editor.
- Automatically registers the bundled Lovelace card as a dashboard resource in storage mode, updating existing entries on integration upgrades.
- Unified mode, fan, setpoint, schedule, and shower-mode changes from touch, web, MQTT, and the local API through shared control functions.
- Fixed setpoint limits so Celsius uses 10–35 °C instead of the Fahrenheit 50–95 range.
- Fixed MQTT schedule edits comparing the wrong day index, MQTT fan mode not being validated, and schedule resume not restoring scheduled temperatures.
- Changed the web `/control` endpoint to validate modes and apply changes on the main loop.
- Reduced home-page memory usage by avoiding a second page copy and serving shared CSS and JavaScript separately.
- Redacted WiFi and MQTT passwords from startup logs and the OpenWeatherMap API key from serial output.
- Added repository-owned tests for the local API, Home Assistant config flow/entities/services, and dashboard card; run them in CI with Hassfest and HACS validation.
- Documented the local API v1 contract, authentication, settings, schedule, and network security requirements.

## [1.5.010] - 2026-11-14
- Added a pinned startup diagnostic summary and persistent current and previous boot logs with one-time filesystem initialization.
- Limited debug log copies to the most recent 8 KB and added home-page allocation diagnostics to investigate memory pressure.

## [1.5.009] - 2026-11-14
- Removed competing display-driver backlight PWM attachments so the application's existing PWM control retains ownership across all supported panel types.
- Corrected the backlight ownership conflict that could leave the screen lit with stale values during display sleep, while preserving light-sensor dimming and brightness settings.
- Limited temperature background clearing to the area above the heating, cooling, and fan badges to prevent clipping, and ensured badges redraw on full display refreshes.

## [1.5.008] - 2026-07-23
- Split fan relay requirement into separate settings for heating and cooling.
- Updated web settings and TFT settings UI to expose independent fan relay toggles for heat and cool.
- Added backward compatibility for legacy single `fanRelayNeeded` clients by mapping to both new flags.
- Fixed hydronic fan safety guard regression by keying hydronic lockout fan blocking to the heating fan requirement only.

## [1.5.007] - 2026-06-29
- Fixed MQTT `target_temperature` publishing to always republish on HVAC mode change, preventing stale heat setpoints from being shown in cool mode.
- Hardened MQTT command handling by validating incoming HVAC mode values and constraining MQTT target temperature commands to valid bounds.
- Corrected MQTT HVAC `action` reporting to detect cooling when any configured cooling relay path is active (including EU relay selections).
- Updated MQTT schedule override state publishing to send explicit `active`/`inactive` values to avoid stale override status.

## [1.5.006] - 2026-06-22
- Fixed COOL mode relay control to re-assert `activateCooling()` every control cycle while cooling demand is active.
- Prevented a stale-state condition where `coolingOn=true` could remain set while the physical cooling relay had been forced LOW.
- Improved relay-state recovery behavior so toggling modes is no longer required to re-energize cooling after an external relay-off event.

## [1.5.005] - 2026-06-22
- Fixed auto-mode HVAC control logic to use dead-zone hold behavior with a single setpoint and swing.
- Prevented on/off transitions while temperature remains inside the dead zone.
- Updated auto-mode transitions so heating/cooling turn off at the setpoint boundary rather than immediately on dead-zone re-entry.

## [1.5.004] - 2026-05-14
- Hardened OTA and manual reboot reconnect logic in web UI to prevent blank page and false failure after update or reboot.
- Fixed DS18B20 sensor regression by making OneWire GPIO41 patch persistent in build process.
- Improved process/tooling: enforced version/changelog sync, explicit approval for version changes, and robust release workflow.
- No functional changes to user-facing features beyond bugfixes and reliability improvements.

## [1.5.003] - 2026-05-14
- Web UI status refresh stabilization:
  - Replaced reload-based status updates with in-place `/status` polling updates.
  - Added no-cache headers for `/` and `/status` responses.
  - Removed conflicting duplicate tab script logic.
- OTA UX and reliability updates:
  - Fixed stale OTA filename/file-input behavior requiring fresh `.bin` selection each run.
  - Added clearer file selection state and disabled upload button until valid selection.
  - Redirect to `/?tab=status` after OTA completion and confirmed `/version` response.
  - Removed legacy standalone OTA page generator in favor of embedded OTA path only.
- Route cleanup:
  - Redirected `/settings` route to embedded settings tab at `/?tab=settings`.
- Tooling:
  - Updated VS Code build tasks to use `./build.sh all` and `./build.sh clean all`.

## [1.5.002] - 2026-05-13
- Fixed display behavior in OFF mode.
- Added non-blocking delay when switching modes.

## [1.5.001] - 2026-05-13
- Added US/EU thermostat region mode.
- Added EU humidity logic and EU relay selection behavior.
- Added display fixes and documentation updates.

## [1.5.000] - 2026-05-05
- Release 1.5.000.

## [1.4.016] - 2026-04-30
- Added SHT45 sensor support.
- Updated display behavior.
- Added backup heat code.

## [1.4.015] - 2026-04-15
- Release 1.4.015.

## [1.4.014] - 2026-03-08
- Display/layout cleanup.
- Hydronic lockout fan stability improvements.

## [1.4.013] - 2026-03-08
- Added DS18B20 sensors to Home Assistant MQTT integration.

## [1.4.012] - 2026-03-08
- Fixed DS18B20 sensors on GPIO41 (ESP32-S3).

## [1.4.009] - 2026-02-22
- Added touch calibration system.
- Enhanced fan control.
- Added dual hydronic sensor support.

## [1.4.003] - 2026-02-22
- Fixed brightness persistence in NVM (follow-up fix).
- Enabled display sleep.

## [1.4.002] - 2026-02-22
- Initial fix attempt for brightness not saving to NVM.

## [1.4.001] - 2026-01-24
- Added bidirectional MQTT schedule synchronization.

## [1.4.0] - 2026-01-04
- Major build system improvements.
- Firmware organization improvements.

## [1.3.9] - 2026-01-01
- Added comprehensive debug logging to web console.
- Added fan cycle debugging.

## [1.3.8] - 2025-12-22
- Release 1.3.8.

## [1.3.7] - 2025-12-19
- Fixed fan relay oscillation bug when manual ON mode conflicted with HVAC fan control.
- Updated schematic and PCB for missing trace.

## [1.3.6] - 2025-12 (documented module update)
- Weather module updates documented in `WEATHER_UPDATES_v1.3.5.md`:
  - Fixed negative high/low weather temperature display logic.
  - Added weather force-update capability.
  - Added weather HTTP timeout handling.
  - Updated weather default update interval.
  - Added Wi-Fi IP logging improvements.

## [1.3.5] - 2025-12-06
- Initial commit.

## Notes
- Historical versions above are derived from version-bump commits in `src/Main-Thermostat.cpp`.
- Some intermediate versions may not be present if they were not tagged by a version-string change commit.
