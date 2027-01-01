# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Releases up to 10.9 used a two-part version number; their entries are kept below as they were written, sorted into
Added, Changed, Removed, Fixed and Security. Releases 0.1 to 10.7 are Axel Koegler's, from [his AlphaESS
package](https://projects.hillviewlodge.ie/alphaess/), which this repository started from. From 10.10.0 on, versions
follow Semantic Versioning.

## [Unreleased]

### Changed

- Switching on Force Export, Force Import, Peak Shaving or Excess Export now turns the other modes off at once, as Force Charging, Force Discharging and Manual Dispatch already did. They used to wait for the next change of the house load or the PV production, and if the mode that was still running reacted to that change first, it turned the new one off again. A new automation, `automation.alphaess_mode_takeover`, does this.

### Fixed

- Switching on Excess Export while another mode charges from the grid no longer leaves that other mode on with the inverter already stopped. Excess Export paused right away because of the grid import, and never got to turning the other mode off.
- Force Export and Force Import no longer run a few seconds too long when they start right after another mode ended. The end of that other mode could cancel their timer, which then started again at their next write.
- The Dispatch Reset button now only responds when you press it. Giving it another name or icon, disabling or removing it, or adding it back used to write a stop to the inverter too, also with VPP Mode on.

## [13.0.0] - 2027-01-01

This release is the result of close collaboration with Axel Koegler, whose [AlphaESS package](https://projects.hillviewlodge.ie/alphaess/) this repository started from. Merging the two dispatch resets is his work, and the fixes below came out of testing it.

### Changed

- **Breaking:** the two dispatch reset automations are one now, `automation.alphaess_dispatch_reset`, and its button is `input_button.alphaess_helper_dispatch_reset` (that button existed already, but did nothing). If your dashboard is a copy of `alphaess_view.yaml`, paste the file again or change the entity of its Dispatch Reset row. If your own automation or dashboard uses a name ending in `dispatch_reset_full`, drop the `_full`. If your own automation runs `automation.alphaess_dispatch_reset`, note that it now turns every mode off too.
- Force Charging, Force Discharging and Manual Dispatch now always wait 2 seconds before they write to the inverter, also when nothing else was running. That leaves room for the stop of a mode that ended just before.

### Removed

- `automation.alphaess_dispatch_reset_full` and `input_button.alphaess_helper_dispatch_reset_full`, replaced by the ones above.

### Fixed

- A mode that your own automation starts the moment another mode ends now keeps running, no matter how the other one ended: you switched it off, its timer ran out or it reached its cutoff SoC. The reset used to turn every mode off, also the one that had just started. Sometimes the inverter then kept running that mode until its duration ended, sometimes it never started it at all. Now a finished timer or a reached cutoff ends only its own mode, and the stop of that mode always goes out before the start of the next one.
- A mode that you turn off again within 2 seconds, while it waits for the mode before it to stop, no longer starts on the inverter anyway.
- Peak Shaving and Excess Export no longer write a start to the inverter when they pause within 2 seconds of taking over from another mode. The battery then stayed under their control for up to 5 minutes, although they were paused.
- Manual Dispatch no longer starts again when you switch it off within 2 seconds of selecting another dispatch mode.
- Force Charging and Force Discharging no longer end right after they started because the battery had been idle just before. When the battery is reported idle in the first 15 seconds of a mode, the mode now ends 20 seconds later, and only if the battery is still idle then.
- Turning on VPP Mode at the very moment a mode writes to the inverter no longer leaves the timer of that mode running.

## [12.0.0] - 2026-12-29

### Added

- `binary_sensor.alphaess_battery_idle`, on once the battery power has been between -50 and 50 W for 10 s, from 12.2 of
  Axel Koegler's package.

### Changed

- Force Import keeps running when the house needs more than the Force Import power. It used to pause and hand control
  back to the inverter, so a heat pump that ran all night kept it paused. Now the battery covers what the house needs
  above the Force Import power plus PV, down to the Discharging Cutoff SoC, and the grid import stays at the Force
  Import power. This is Axel Koegler's rework from 12.1 of [his AlphaESS
  package](https://projects.hillviewlodge.ie/alphaess/). Force Import also no longer stops when the inverter leaves
  Online mode, the same as Force Charging.
- With Force Import Hold on and a Cutoff SoC below 100%, solar above the house load keeps charging the battery once the
  cutoff is reached, until the duration ends. That solar used to go to the grid. The grid itself still stops charging at
  the cutoff. This is Axel Koegler's top-up from 12.3.
- With its Hold off, a Force mode now also ends when the battery SoC reaches its cutoff, or when you move the cutoff past
  the SoC or turn Hold off while it is already there. Until now only an idle battery ended it. An idle battery still
  does. For Force Import it now counts only above its cutoff - 2, because the battery now passes through 0 W during
  normal running; Force Export already had such a limit. This is Axel Koegler's rework from 12.2.

### Removed

- The AlphaESS Force Import Pause and AlphaESS Force Import Resume automations,
  `input_boolean.alphaess_helper_force_import_pause` and
  `sensor.alphaess_house_load_pv_production_force_import_power`. If your dashboard is a copy of `alphaess_view.yaml`,
  delete its Force Import Pause row.

### Fixed

- Every dispatch write sends 32000 as Reactive Power again, which is 0 var. Since 10.9 it was 10000, without a source:
  AlphaESS's register list gives this value an offset of 32000. `sensor.alphaess_dispatch_reactive_power` subtracts 32000
  now too. Axel Koegler asked where the 10000 came from, and he was right.

## [11.0.0] - 2026-12-10

### Added

- A Three Phase Unbalance Mode switch (`input_boolean.alphaess_helper_three_phase_unbalance_mode`) for the app's "The
  three phases are unbalanced" setting, register `0x0811`, which the app lets only an installer change. It follows the
  inverter's setting and writes the register when you change it, and also while the register cannot be read (as after
  a restart), like the other inverter settings.

### Changed

- The power diagrams use the [Plotly Graph Card](https://github.com/dbuezas/lovelace-plotly-graph-card) instead of
  apexcharts-card, as Axel Koegler did in 11.9 of [his AlphaESS package](https://projects.hillviewlodge.ie/alphaess/).
  The six views and their time windows stay the same, and you can now zoom and pan. The day views draw the last value
  every 5 minutes instead of 5-minute averages (the minimum for grid consumption), and the instant views draw every
  reading. Why switch now that apexcharts-card is not being archived after all? I follow Axel Koegler's package here,
  so his later diagram changes port over as they are.
- **Breaking:** the new diagram files read `sensor.alphaess_*_diagram`. The 11 template sensors behind them are named
  `AlphaESS ... Diagram` instead of `AlphaESS ... ApexCharts`, as in Axel Koegler's 11.9, so a fresh install gets
  those IDs. An existing install keeps its `sensor.alphaess_*_apexcharts` entities and their history (the unique IDs
  stay as they were), and the new views show nothing for them until you rename them in step 2. Axel Koegler changed
  the unique IDs too, which starts his diagrams with an empty history. After updating the package and restarting Home
  Assistant:
  1. Install the Plotly Graph Card from HACS.
  2. Rename each of the 11 `sensor.alphaess_*_apexcharts` entity IDs to the same ID ending in `_diagram` (Settings >
     Devices & services > Entities, open the sensor, then its settings). Home Assistant moves the history and the
     long-term statistics along.
  3. Paste `power_diagram.yaml` or `power_diagram_extended.yaml` over your power diagram views; the old ApexCharts
     views no longer find their sensors after step 2.
  4. Remove apexcharts-card from HACS if no other card uses it.
- I draw Feed-In in full in the day views; Axel Koegler's 11.9 clipped it at 6 kW (he fixed that on 2026-12-13), and a
  10 kW inverter feeds in more than that.

## [10.12.0] - 2026-12-09

### Added

- `docs/app-settings.md`: what the toggles on the AlphaESS app's Inverter Settings and Other Settings screens do, and
  why "The three phases are unbalanced" does not change a Dutch energy bill, also after net metering ends.
- README: the inverter keeps grid charging plus the backup circuit below the breaker rating set in the app minus 2 A.

### Changed

- `docs/`: the SMILE-G3-T installation manual is the T4-T15 edition V06 (2026-10-23), renamed
  `alphaess_manual_inverter_smile_g3_t4_t15.pdf`.
- The duration sliders (Force Charging, Force Discharging, Force Export, Force Import, Dispatch and Excess Export
  Duration) go up to 720 minutes instead of 480, as in 11.8 of [Axel Koegler's AlphaESS
  package](https://projects.hillviewlodge.ie/alphaess/).

## [10.11.2] - 2026-11-29

### Fixed

- The inverter settings (charging and discharging cutoff SoC, max feed to grid, charging and discharging time
  control and periods) are written only when a user changes them, the register cannot be read, or the new value
  differs from the register. The value a helper copies from the inverter is no longer written straight back, so a
  misread register no longer becomes a setting.
- Synchronise Date & Time writes to the configured Modbus slave ID (`alphaess_modbus_slaveId`) instead of a
  fixed 85.

### Changed

- README: the VPP Mode section says that changing an inverter setting still writes it while VPP Mode is on.

## [10.11.1] - 2026-11-27

### Changed

- README: a contents index below the Overview, the dashboard screenshot updated to 10.11.0 and a screenshot of the
  Energy dashboard.
- README: how to correct an Energy dashboard spike from a grid meter lifetime counter that read 0, and a day the
  daily counters missed during an outage.
- README: a power diagram screenshot of 48 hours.

### Fixed

- The grid meter lifetime counters read `unknown` instead of 0 when the meter reports 0 for one poll
  (`nan_value: 0`, Home Assistant 2025.11 or newer), so the Energy dashboard no longer counts the whole lifetime
  value again in that hour.
- The daily energy counters keep the energy of a Modbus outage or a Home Assistant restart
  (`periodically_resetting: false`, `always_available: true`): it lands in the hour the connection returns
  instead of being lost, also when the outage spans midnight.

## [10.11.0] - 2026-11-25

This release brings in Axel Koegler's changes from 10.8 to 11.6 of [his AlphaESS
package](https://projects.hillviewlodge.ie/alphaess/): the filtered house load and PV production, the Force Hold
switches with Cutoff SoC Hold Monitoring, Peak Shaving, the Total Energy from PV offset, the Excess Export Inverter AC
Limit Offset, System Mode, the Force Import pause that counts PV production and the battery in Total House Load.

### Added

- `AlphaESS Total Energy PV Inverter Consumption` (register 0x0090): the AC-coupled PV inverter's own standby draw.
- `AlphaESS System Mode` (register 0x0805).
- `AlphaESS Total Energy from PV Offset` helper and `AlphaESS Total Energy from PV Calibrated`: Total Energy from PV
  plus the offset, for an inverter whose lifetime counter was reset or replaced.
- `AlphaESS Current House Load Filtered` and `AlphaESS Current PV Production Filtered`: low-pass filtered copies of
  Current House Load and Current PV Production.
- `AlphaESS PV Inverter Energy` (0x08D0) and `AlphaESS PV System Total Energy` (0x08D2): the lifetime PV inverter
  energy and the system total PV energy.
- `AlphaESS Battery SOC Calibration` (0x012F) and `AlphaESS Battery Single Cut Error Code` (0x0130).
- `AlphaESS Inverter Work Mode Name`: the inverter work mode as text (Wait, Online, UPS, Bypass, Fault, ...).
- `AlphaESS Excess Export Inverter AC Limit Offset` helper (0 to 2000 W, default 0): Excess Export treats the
  inverter AC limit as this many W lower.
- Force Charging, Force Discharging, Force Import and Force Export Hold helpers and the `AlphaESS Cutoff SoC Hold
  Monitoring` automation: with its Hold helper off, a Force mode ends once the battery has idled for 10 s, which is
  taken as its cutoff SoC reached (only Force Export also checks the SoC: below its cutoff + 2). Force Charging Hold
  and Force Import Hold are on after every Home Assistant start, the other two off.
- Peak Shaving: the `AlphaESS Peak Shaving`, `AlphaESS Peak Shaving Pause` and `AlphaESS Peak Shaving Resume`
  automations, the Peak Shaving, Peak Shaving Pause, Peak Shaving Cutoff SoC and Peak Shaving Power helpers and the
  `AlphaESS Template Peak Shaving Power` number. At or above the Peak Shaving Cutoff SoC, while PV production
  exceeds the house load or while the inverter is not Online, Peak Shaving pauses and the inverter runs its own
  mode; below the cutoff the battery holds at 0 W and discharges only by what the house load minus PV production
  exceeds the Peak Shaving Power, so the grid import stays at about that power. A new install starts at
  4 % and 0 kW, which keeps it paused until the cutoff is set. Starting another mode, Dispatch Reset Full and
  turning VPP Mode on switch Peak Shaving off, and Peak Shaving switches the other modes off when it runs.
- `AlphaESS Excess Export Duration` helper (0 to 480 min, step 5, default 0 = no limit) and the `AlphaESS Excess
  Export Timer`: with a duration set, Excess Export turns itself off that long after its first dispatch write, also
  while paused; changing the duration while Excess Export is on restarts the countdown from then with the new value,
  and 0 stops it.

### Changed

- README: a new dashboard screenshot, a screenshot and time-window table for every power diagram view, an Energy
  Dashboard setup guide, and the recorder history (3 days) the Yesterday and 3 Day views need.
- `AlphaESS Total Energy from PV Meter` is rounded to 2 decimals, and the ApexCharts helper sensors are named
  `AlphaESS ...` (was `AlphaEss ...`); their entity ids do not change.
- The filtered house load and PV production now feed Force Export, Force Import, Excess Export and these
  sensors: Excess Power, "House Load - PV Production > Force Import Power" and the House Load and PV Production
  ApexCharts sensors. Each read falls back to the unfiltered sensor while the filtered one has no value.
- Total House Load is now grid import - feed-in - (battery charge - discharge) + PV + PV meter, the same sum as
  Today's House Load (it was PV + grid import - feed-in, which also counted the energy the battery took in and did
  not give back, and left out an AC-coupled PV inverter), with state class `total` instead of `total_increasing`.
  After the update it drops once by the battery's lifetime charge minus discharge (over 100 kWh on the tested
  system) and, with an AC-coupled PV inverter, rises once by the PV meter's lifetime total; the long-term
  statistics show that step in the hour of the update.
- Dashboard: a Hold switch under each Force mode; Peak Shaving with its Pause, Power and Cutoff SoC; the Excess
  Export Duration, Timer and Inverter AC Limit Offset; Inverter Work Mode Name and System Mode under Other; Battery
  SOC Calibration and Battery Single Cut Error Code; Total Energy PV Inverter Consumption, PV Inverter Energy and PV
  System Total Energy under Total, where Total Energy from PV now shows the calibrated value. The Force Import and
  Excess Export pause rows are named Pause.

### Fixed

- Changing the Force Import Power slider while Force Import runs no longer makes the battery discharge: the update
  now writes the same setpoint as Force Import itself (charge = import power + PV - house load). Changing the Force
  Export Power slider likewise writes the Force Export setpoint (discharge = house load + export power - PV)
  instead of the bare export power.
- Force Import no longer pauses while PV production still covers the gap: the pause and resume now compare house
  load minus PV production with the import power, and the pause also re-checks when PV production changes. The
  helper sensor is renamed to "AlphaESS House Load - PV Production > Force Import Power"
  (`sensor.alphaess_house_load_pv_production_force_import_power`).
- Total Energy Feed to Grid (PV) reads register 0x0092 instead of 0x0090: on AC-coupled PV inverters 0x0090 counts
  the inverter's standby draw and stayed near zero. Systems without an AC PV meter read 0 on both. With an
  AC-coupled PV inverter the sensor jumps once to the real total after the update; if it feeds the Energy
  dashboard, adjust that step under Developer Tools > Statistics.
- Current House Load no longer reads 0 during a grid outage: in UPS mode it falls back to PV production + battery
  power when the grid reads 0.
- Inverter values that read `unknown` or `unavailable` no longer break automations or template sensors: the Force
  Export, Force Import, Excess Export and helper sync automations skip the run until the source sensors are numbers
  again (Force Import Pause skips only its PV check and still pauses on the inverter work mode), and template sensors
  (Current House Load, Current PV Production, Total House Load and others) go unavailable instead of showing a
  partial value. Battery Full no longer goes unavailable when the battery status reads 0.
- Current House Load no longer drops to 0 for a moment when PV, battery and grid power update at different
  moments: it keeps its last value while their sum is 0 or below.
- Dispatch SoC shows 100% instead of 102% after a full-charge dispatch: the sensor is capped at 100.

## [10.10.0] - 2026-11-24

Dispatch corrections for [#1](https://github.com/ramonvanraaij/ha-alphaess-modbus/issues/1) and
[#2](https://github.com/ramonvanraaij/ha-alphaess-modbus/issues/2), and coexistence with an external dispatch
controller such as an energy supplier's virtual power plant (VPP) or cloud battery trading. When upgrading,
replace the whole `integration_alpha_ess.yaml` package: the dispatch automations now depend on the new VPP Mode
helper.

### Added

- VPP Mode switch `input_boolean.alphaess_helper_vpp_mode` ("AlphaESS VPP Mode") for setups where an external
  controller drives the dispatch registers `0x0880-0x088A`. Its state survives restarts. While it is on, Home
  Assistant makes no dispatch writes of its own:
  - the resets on Home Assistant start, on Modbus connection loss and on dispatch timer expiry skip the write;
  - Force Charging, Force Discharging, Force Export, Force Import, Manual Dispatch and Excess Export refuse to
    start: they switch back off and post a notification;
  - the slider updates (power, duration, cutoff SoC, dispatch mode, PV switch) and the Excess Export / Force
    Import pause logic write nothing;
  - only the Dispatch Reset Full button still writes the neutral block.
- `AlphaESS_VPP_Mode_On` automation: turning VPP Mode on releases every dispatch helper and timer, and clears a
  running Home Assistant dispatch once.
- The VPP Mode switch on the Charging and Dispatch cards of `alphaess_view.yaml`.

### Changed

- README: documented VPP Mode, how to recognise a dispatch that comes from outside Home Assistant, and the short
  battery/export transient a dispatch mode change can cause.

### Fixed

- The Dispatch SoC target now uses the vendor scale of 0.4 %/bit (SoC x 2.5), as measured on a SMILE-G3-T10; 100% is
  still written as 255 so a full charge fills the battery. `AlphaESS_Dispatch_SoC` reads back with scale 0.4 (a raw
  255 shows as 102%). This reverses the 0.392 change of 8.6 of [Axel Koegler's AlphaESS
  package](https://projects.hillviewlodge.ie/alphaess/) for targets below 100%; a SMILE-B3 measures 0.392 %/bit.
- The alias of `AlphaESS_Update_Dispatch_Duration` duplicated "AlphaESS Update Force Charging Duration".
- README dispatch reference: the power value sits in the low word `0x0882` (`0x0881` is the high word and stays
  0), SoC is 0.4 %/bit, the PV Switch and Flow Direction values, which modes use the power parameter (Mode 5
  takes a power limit, Modes 4, 6, 7 and 19 ignore it), the OSW mode list, Scenario B and the dead man's switch
  description.

## [10.9] - 2026-07-16

Added battery cell-health registers and daily self-sufficiency/self-consumption calculations, cross-checked against the senalse/ha-alphaess-modbus fork; the two KPI formulas were verified live against the running SMILE-G3-T10 instance via the Home Assistant REST API.

### Added

- Added AlphaESS_Battery_Min_Cell_Voltage (0x0107), AlphaESS_Battery_Max_Cell_Voltage (0x010A) and AlphaESS_Battery_Capacity (0x0119); addresses, scales and units verified against the vendor register map.
- Added AlphaESS_Battery_Cell_Voltage_Delta template sensor for imbalance monitoring.
- Added AlphaESS_Self_Sufficiency_Today and AlphaESS_Self_Consumption_Today template sensors, built from the existing daily utility meters and AlphaESS_Today_s_House_Load.

### Changed

- Updated alphaess_view.yaml to display the new sensors in the Battery and Today sections.

### Fixed

- Fixed a double space in the AlphaESS Backup Power Inverter L2 sensor name (0x0416); unique_id, address, and entity_id are unaffected.

## [10.8] - 2026-05-10

Extensive refactor and stabilization for SMILE-G3-T10.

### Added

- Added commented-out registers for AUX (Dry Contact) and Generator Controls (0x2200-0x225D) for users with external appliances or auto-start generators.
- Added commented-out dashboard cards for AUX and Generator controls in alphaess_view.yaml.
- Added developer attribution to all YAML files.
- Added missing current and voltage sensors verified against live inverter:
  - AlphaESS_Current_Phase_A/B/C_Grid (0x0017-0x0019): grid current per phase
  - AlphaESS_Current_Phase_A/B/C_PV_Meter (0x0097-0x0099): PV meter current per phase
  - AlphaESS_Voltage_Inverter_L1/L2/L3 (0x0400-0x0402): inverter AC voltage per phase
  - AlphaESS_Current_Inverter_L1/L2/L3 (0x0403-0x0405): inverter AC current per phase
  - AlphaESS_Battery_Charge_Cutoff_Voltage (0x0113): battery charge cutoff voltage
  - AlphaESS_Battery_Discharge_Cutoff_Voltage (0x0114): battery discharge cutoff voltage

### Changed

- Restructured and modernized alphaess_view.yaml to use a standard 'sections' dashboard layout.
- Standardized utility_meter naming to 'today_s' and normalized entity IDs to lowercase.
- Standardized documentation filenames in docs/ to lowercase snake_case.
- Reorganized documentation: extracted historical change log to CHANGELOG.md, added a comprehensive README.md.
- Updated alphaess_view.yaml to display all new sensors in Grid, PV Output, and Battery sections.

### Removed

- Removed HHE MEC specific registers (0x072C-0x072F) which are unsupported and cause "Entity not found" errors on standard SMILE-G3 models.

### Security

- Secured sensitive data by extracting it to SECRETS.md encrypted via git-crypt.

## [10.7] - 2026-05-02

### Changed

- Adjusted Sensor Data Types

## [10.6] - 2026-04-29

### Added

- Added AlphaESS_Dispatch_PV_Switch, alphaess_helper_dispatch_pv_switch, AlphaESS_Update_Dispatch_PV_Switch, adjusted all Dispatch related automations

## [10.5] - 2026-04-13

### Added

- Added AlphaESS_Force_Import, AlphaESS_Force_Import_Pause, AlphaESS_Force_Import_Resume, AlphaESS_Update_Force_Import_Cutoff_SoC, AlphaESS_Update_Force_Import_Duration, AlphaESS_Update_Force_Import_Power and related helpers, modified affected automations accordingly

## [10.4] - 2026-04-05

### Changed

- Updated input_boolean.turn_off, timer.start, timer.cancel syntax

## [10.3] - 2026-03-28

### Added

- Added AlphaESS_EMS_Version_Low_Suffix, adjusted AlphaESS_EMS_Version_Normalised accordingly

## [10.2] - 2026-03-27

### Fixed

- Fixed AlphaESS_Today_s_House_Load, AlphaESS_Total_Energy_from_PV_Meter

## [10.1] - 2026-03-13

### Fixed

- Fixed AlphaESS_Current_House_Load (again) to avoid double figures when in UPS Mode

## [10.0] - 2026-03-10

### Added

- Added AlphaESS_Filter_Clipping and alphaess_helper_clipping

## [9.9] - 2026-02-14

### Added

- Added AlphaESS_System_Fault

## [9.8] - 2026-02-12

### Changed

- Adjusted template sensors, adding device_class and state_class

## [9.7] - 2026-01-24

### Added

- Added AlphaESS_Force_Export and related helpers, added AlphaESS_Update_Force_Export_Cutoff_SoC, AlphaESS_Update_Force_Export_Duration, AlphaESS_Update_Force_Export_Power, modified affected automations accordingly

## [9.6] - 2026-01-05

### Added

- Added AlphaESS_IP_Method, AlphaESS_Local_IP, AlphaESS_Subnet_Mask, AlphaESS_Gateway and their corresponding normalised templates

## [9.5] - 2026-01-05

### Changed

- Reduced scan_interval for AlphaESS_Power_Grid, AlphaESS_Power_Battery (5s to 1s)

## [9.4] - 2026-01-01

### Added

- Added warnings & faults sensors

## [9.3] - 2025-12-25

### Fixed

- Fixed bug in AlphaESS_Update_Force_Discharging_Power

## [9.2] - 2025-12-15

### Added

- Added sensors to improve Power Diagram performance

## [9.1] - 2025-12-07

### Added

- Added AlphaESS_Synchronise_Date_Time and related helper

## [9.0] - 2025-11-07

### Changed

- Adjusted AlphaESS_Excess_Export calculation to support hybrid setups, reduced scan_interval for AlphaESS_Active_Power_PV_Meter (5s to 1s)

## [8.9] - 2025-10-28

### Changed

- Modified AlphaESS_Current_House_Load to include inverter's power consumption, commented out initial values

## [8.8] - 2025-10-14

### Changed

- Simplified writing the Dispatch registers, improving performance and readability

## [8.7] - 2025-09-27

### Changed

- Modified Power Diagram, making "AlphaESS Energy Feed to Grid (Meter) (Derivative)" and AlphaESS_Total_Energy_Feed_to_Grid_Meter_with_Heartbeat obsolete

## [8.6] - 2025-09-21

### Changed

- Adjusted AlphaESS_Dispatch_SoC scale from 0.4 to 0.392 to compensate for stopping before reaching 100%, changed related automations accordingly

## [8.5] - 2025-09-15

### Fixed

- Fixed bug in AlphaESS_Excess_Export_Pause and AlphaESS_Excess_Export_Resume that prevented proper operation on new installations

## [8.4] - 2025-09-09

### Changed

- Adjusted alphaess_helper_inverter_ac_limit

## [8.3] - 2025-09-04

### Fixed

- Fixed bug in AlphaESS_Excess_Export_Pause

## [8.2] - 2025-08-25

### Added

- Added AlphaESS_Power_Inverter_L1/L2/L3, AlphaESS_Backup_Power_Inverter_L1/L2/L3

## [8.1] - 2025-08-21

### Changed

- Replaced all Dispatch Mode related automations and helpers with one AlphaESS_Dispatch automation

## [8.0] - 2025-08-14

### Changed

- Reworked all Dispatch Mode related automations and helpers

## [7.9] - 2025-08-11

### Added

- Added AlphaESS_No_Battery_Charge and related helper, modified AlphaESS_Dispatch_Reset accordingly, modified AlphaESS_Current_House_Load to avoid double figures when in UPS Mode

## [7.8] - 2025-08-10

### Changed

- Modified AlphaESS_Current_House_Load to filter out negative values

## [7.7] - 2025-08-04

### Added

- Added AlphaESS_Template_Force_Charging_Power, AlphaESS_Template_Force_Disharging_Power to enable dynamic range adjustment for AlphaESS_Force_Charging_Power and AlphaESS_Force_Discharging_Power

## [7.6] - 2025-07-24

### Added

- Added AlphaESS_OvP10, AlphaESS_OvP10_Time

## [7.5] - 2025-07-18

### Added

- Added AlphaESS_Battery_Full

## [7.4] - 2025-07-16

### Added

- Added AlphaESS_Force_Discharging and related helpers, renamed AlphaESS_Charging_Now to AlphaESS_Force_Charging, renamed related helpers, added AlphaESS_Force_Charging_Power, AlphaESS_Force_Charging_Duration, modified AlphaESS_Dispatch_Reset accordingly

## [7.3] - 2025-07-05

### Added

- Added AlphaESS_Battery_Status, AlphaESS_Battery_Current

## [7.2] - 2025-06-12

### Changed

- Adjusted alphaess_helper_inverter_ac_limit

## [7.1] - 2025-06-10

### Changed

- Adjusted AlphaESS_OvP_L2 and AlphaESS_OvP_L2_Time, added AlphaESS_OvP_L3, AlphaESS_OvP_L3_Time, AlphaESS_UvP_L3, AlphaESS_UvP_L3_Time, AlphaESS_OfP_L3, AlphaESS_OfP_L3_Time, AlphaESS_UfP_L3, AlphaESS_UfP_L3_Time

## [7.0] - 2025-05-17

### Added

- Added alphaess_helper_inverter_ac_limit and adjusted AlphaESS_Excess_Export accordingly

## [6.9] - 2025-05-07

### Changed

- Rounded AlphaESS_Total_House_Load down to two decimal points

## [6.8] - 2025-05-05

### Changed

- Adjusted AlphaESS_Excess_Export sensitivity

## [6.7] - 2025-04-15

### Added

- Added AlphaESS_OfP_L1, AlphaESS_OfP_L1_Time, AlphaESS_OfP_L2, AlphaESS_OfP_L2_Time, AlphaESS_UfP_L1, AlphaESS_UfP_L1_Time, AlphaESS_UfP_L2, AlphaESS_UfP_L2_Time

## [6.6] - 2025-04-14

### Added

- Added Grid Safety registers: AlphaESS_Grid_Regulation (Details see Note 8 in AlphaESS-ModbusRegisterParameterList.pdf), AlphaESS_OvP_L1, AlphaESS_OvP_L1_Time, AlphaESS_OvP_L2, AlphaESS_OvP_L2_Time, AlphaESS_UvP_L1, AlphaESS_UvP_L1_Time, AlphaESS_UvP_L1, AlphaESS_UvP_L2_Time

## [6.5] - 2025-04-04

### Changed

- Adjusted AlphaESS_Excess_Export_Pause sensibility, added AlphaESS_Excess_Export_Resume condition

## [6.4] - 2025-04-03

### Changed

- Increased AlphaESS_Excess_Export_Resume wait time after fault to 10 minutes

## [6.3] - 2025-03-28

### Changed

- Changed AlphaESS_Excess_Export_Resume trigger from "state" to "time_pattern", improved overall AlphaESS_Excess_Export_Pause/AlphaESS_Excess_Export_Resume logic

## [6.2] - 2025-03-24

### Added

- Added Inverter Work Mode handling to both AlphaESS_Excess_Export_Pause and AlphaESS_Excess_Export_Resume

## [6.1] - 2025-03-08

### Changed

- Reduced scan_interval for AlphaESS_PV1_Power, AlphaESS_PV2_Power, AlphaESS_PV3_Power, AlphaESS_PV3_Power (5s to 1s) and AlphaESS_Voltage_Phase_A_Grid, AlphaESS_Voltage_Phase_B_Grid, AlphaESS_Voltage_Phase_C_Grid (60s to 5s)

## [6.0] - 2025-03-05

### Added

- Added AlphaESS_Clipping, reworked AlphaESS_Excess_Export

## [5.9] - 2025-02-28

### Changed

- Changed trigger for AlphaESS_Excess_Export_Pause and AlphaESS_Excess_Export_Resume

## [5.8] - 2025-02-27

### Added

- Added AlphaESS_Update_Charging_Discharging_Control

## [5.7] - 2025-02-20

### Added

- Added AlphaESS_PV3_Voltage, AlphaESS_PV3_Current, AlphaESS_PV4_Voltage, AlphaESS_PV4_Current

## [5.6] - 2024-11-28

### Added

- Added AlphaESS_Modbus_Baud_Rate, moved from Dec addresses to Hex, removed holding, precision and scale when default

## [5.5] - 2024-11-18

### Fixed

- Fixed broken utility meters

## [5.4] - 2024-11-14

### Fixed

- Fixed broken entities by re-adding "AlphaESS" prefixes, removed "AlphaESS" prefixes in alphaess_view.yaml instead

## [5.3] - 2024-11-12

### Fixed

- Fixed AlphaESS_Total_House_Load to avoid spikes during start-up, adjusted syntax for automations

## [5.2] - 2024-11-11

### Removed

- Removed obsolete "AlphaESS" prefixes

## [5.1] - 2024-11-10

### Added

- Added total and today sensor/utility meter for AlphaESS_Active_Power_PV_Meter

## [5.0] - 2024-11-09

### Added

- Added AlphaESS_Throttle_Charge, alphaess_helper_throttle_charge, AlphaESS_Load_Following, alphaess_helper_load_following and AlphaESS_Active_Power_PV_Meter

## [4.9] - 2024-11-02

### Added

- Added AlphaESS_System_Time_YYMM, AlphaESS_System_Time_DDHH, AlphaESS_System_Time_MMSS sensors and AlphaESS_System_Date, AlphaESS_System_Time templates, changed some templates to suppress errors in home-assistant.log during shutdown

## [4.8] - 2024-10-25

### Added

- Added AlphaESS_BMS_Version_Normalised and AlphaESS_EMS_Version_Normalised

## [4.7] - 2024-10-24

### Added

- Added AlphaESS_SoH_Battery

## [4.6] - 2024-10-22

### Added

- Added AlphaESS_PV_Capacity_Storage, AlphaESS_PV_Capacity_of_Grid_Inverter and AlphaESS_Backup_Power_Inverter, renamed AlphaESS_BMU_Version to AlphaESS_BMS_Version

## [4.5] - 2024-10-21

### Added

- Added AlphaESS_Charging_Cutoff_SoC and AlphaESS_Update_Charging_Cutoff_SoC_Slider automation

## [4.4] - 2024-10-20

### Added

- Added AlphaESS_Discharging_Periods and all dependencies, updated complementing alphaess_view.yaml

## [4.3] - 2024-10-19

### Changed

- Changed the modbus.write_register syntax to support Modbus RTU > TCP converters

## [4.2] - 2024-10-17

### Added

- Added AlphaESS_Charging_Periods and AlphaESS_Update_Charging_Periods, added AlphaESS_Charging_Now Timer, deleted AlphaESS_Charging_Default, limited alphaess_helper_discharging_cutoff_soc to 4%-100%, replaced AlphaESS_Today_s_House_Load

## [4.1] - 2024-10-12

### Added

- Added normalised templates AlphaESS_Charging_Period_1 and AlphaESS_Charging_Period_2

## [4.0] - 2024-10-09

### Fixed

- Fixed AlphaESS_Total_Energy_Feed_to_Grid_Meter_with_Heartbeat to eliminate template error in home-assistant.log during start-up

## [3.9] - 2024-10-08

### Changed

- Changed AlphaESS_Charging_Now to use Dispatch registers instead of Time Period Control registers to reduce unnecessary flash memory writes

## [3.8] - 2024-10-07

### Added

- Added alternative AlphaESS_Current_House_Load calculation to replicate the "Real-time Power Graph" of App/WebUI, added alternative AlphaESS_Total_House_Load calculation

## [3.7] - 2024-10-03

### Changed

- Adjusted syntax for automations following HA 2024.10 update

## [3.6] - 2024-09-23

### Added

- Added AlphaESS_Update_Discharging_Cutoff_SoC_Slider and AlphaESS_Update_Max_Feed_To_Grid_Slider automation

## [3.5] - 2024-09-22

### Changed

- Tweaked AlphaESS_Excess_Export_Pause and AlphaESS_Excess_Export_Resume sensitivity

## [3.4] - 2024-09-09

### Changed

- Changed AlphaESS_Excess_Export calculation for two different scenarios, PV Output > House Load and PV Output > Inverter Limit

## [3.3] - 2024-09-09

### Changed

- Changed AlphaESS_Excess_Export_Pause threshold from "above: 0" to "above: 50", changed AlphaESS_Excess_Export_Resume trigger from AlphaESS_Power_Grid to AlphaESS_Excess_Power and changed from "below: 0" to "above: 50", both to reduce sensitivity

## [3.2] - 2024-09-03

### Changed

- Changed AlphaESS_Excess_Power, introducing a dead man's switch by reducing Dispatch Time from 10h to 5min and changed AlphaESS_Dispatch_Reset to trigger at startup and connection loss

## [3.1] - 2024-09-01

### Changed

- Changed AlphaESS_Excess_Power to suppress negative values, added AlphaESS_Excess_Export_Pause and AlphaESS_Excess_Export_Resume and logic to pause/resume the export to serve house loads

## [3.0] - 2024-08-31

### Changed

- Renamed AlphaESS_Dispatch_Initiate to AlphaESS_Force_Discharge and alphaess_helper_dispatch_initiate to alphaess_helper_force_discharge

## [2.9] - 2024-08-31

### Added

- Added AlphaESS_Excess_Export automation, AlphaESS_Helper_Excess_Export helper switch, AlphaESS_Excess_Power and changed AlphaESS_Dispatch_Reset to react on AlphaESS_Helper_Excess_Export

## [2.8] - 2024-08-28

### Added

- Added AlphaESS_BMU_Version, AlphaESS_LMU_Version, AlphaESS_ISO_Version, AlphaESS_Inverter_Version AlphaESS_Inverter_ARM_Version, AlphaESS_EMS_Version and tidied up some sensor measurement units

## [2.7] - 2024-08-13

### Changed

- Updated author information and documentation link

## [2.6] - 2024-08-12

### Added

- Added AlphaESS_Inverter_Work_Mode (Details see Note 5 in AlphaESS-ModbusRegisterParameterList.pdf)

## [2.5] - 2024-05-24

### Changed

- Replaced "Alpha ESS*" and "Alpha_ESS*" with "AlphaESS*", changed "Total Energy Charge Battery from Grid" to "AlphaESS Total Energy Charge Battery from Grid"

## [2.4] - 2024-05-13

### Added

- Added additional header information

## [2.3] - 2024-03-07

### Fixed

- Fixed "Charging Now" delay

## [2.2] - 2024-03-05

### Changed

- Changed "Charging Default" to charge from 2:00-6:00 and extended "Dispatch" to 2.5h

## [2.1] - 2024-03-01

### Changed

- Changed Dispatch SoC to 20%

## [2.0] - 2024-02-27

### Added

- Added 6 Utility Meters for Today's Calculations, renamed some _Current and some _Total entities and fixed calculations based on these

## [1.9] - 2024-02-23

### Added

- Added "AlphaESS Energy Feed to Grid (Meter) (Derivative)" for Power Diagram support

## [1.8] - 2024-02-23

### Added

- Added AlphaESS_Total_Energy_Feed_to_Grid_Meter_with_Heartbeat to fix Derivative integration

## [1.7] - 2024-02-21

### Changed

- Renamed AlphaESS_Total_Energy_Feed_to_Grid (added _Meter), AlphaESS_Total_Energy_Consumption_from_Grid (added _Meter), added AlphaESS_Total_Energy_Feed_to_Grid_PV and adjusted AlphaESS_Total_House_Load

## [1.6] - 2024-02-03

### Changed

- Renamed AlphaESS_Time_Period_Control to AlphaESS_Charging_Time_Period_Control

## [1.5] - 2024-01-26

### Added

- Added day rollover logic to "Charging Now" automation

## [1.4] - 2024-01-25

### Added

- Added "Charging Now" automation and cleaned up helpers/automations names

## [1.3] - 2024-01-21

### Added

- Added "Charging" sensors and "Charging" automation

## [1.2] - 2024-01-17

### Changed

- Adjusted "Dispatch" values

## [1.1] - 2024-01-07

### Added

- Added grid power and voltage for 3 phases

## [1.0] - 2024-01-05

### Changed

- Replaced hexadecimal values in "Dispatch" automations with their decimal values

## [0.9] - 2024-01-04

### Changed

- Modified "Dispatch" automations and ran first successful "Dispatch" sequence

## [0.8] - 2024-01-02

### Added

- Added first "Dispatch" automations and started testing

## [0.7] - 2023-12-29

### Changed

- Found additional "Dispatch" details here: https://forums.whirlpool.net.au/thread/9xv6wzmm

## [0.6] - 2023-12-29

### Changed

- Tidied up several senor names and precision values

## [0.5] - 2023-12-14

### Changed

- Found "Dispatch" sequence details here:
  - https://www.storion4you.de/thread/831-modbus-befehl-senden-speicherladung-über-netz-aktivieren/

## [0.4] - 2023-12-11

### Fixed

- Fixed AlphaESS_Total_House_Load and AlphaESS_Current_House_Load calculations

## [0.3] - 2023-12-08

### Changed

- Reviewed https://github.com/umrath/homeassistant_alphaess_modbus_tcp/tree/dispatch but the "Dispatch" implementation was incomplete

## [0.2] - 2023-12-08

### Changed

- Updated with parts from https://github.com/umrath/homeassistant_alphaess_modbus_tcp/tree/target_soc

## [0.1] - 2023-12-05

### Changed

- Took initial copy from https://github.com/snitzelweck92/homeassistant_alphaess_modbus_tcp

[Unreleased]: https://github.com/ramonvanraaij/ha-alphaess-modbus/compare/v13.0.0...HEAD
[13.0.0]: https://github.com/ramonvanraaij/ha-alphaess-modbus/compare/v12.0.0...v13.0.0
[12.0.0]: https://github.com/ramonvanraaij/ha-alphaess-modbus/compare/v11.0.0...v12.0.0
[11.0.0]: https://github.com/ramonvanraaij/ha-alphaess-modbus/compare/v10.12.0...v11.0.0
[10.12.0]: https://github.com/ramonvanraaij/ha-alphaess-modbus/compare/v10.11.2...v10.12.0
[10.11.2]: https://github.com/ramonvanraaij/ha-alphaess-modbus/compare/v10.11.1...v10.11.2
[10.11.1]: https://github.com/ramonvanraaij/ha-alphaess-modbus/compare/v10.11.0...v10.11.1
[10.11.0]: https://github.com/ramonvanraaij/ha-alphaess-modbus/compare/v10.10.0...v10.11.0
[10.10.0]: https://github.com/ramonvanraaij/ha-alphaess-modbus/compare/v10.9...v10.10.0
[10.9]: https://github.com/ramonvanraaij/ha-alphaess-modbus/compare/v10.8...v10.9
[10.8]: https://github.com/ramonvanraaij/ha-alphaess-modbus/releases/tag/v10.8
