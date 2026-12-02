# AlphaESS App Settings

The **Inverter Settings** and **Other Settings** screens of the AlphaESS app hold toggles that AlphaESS does not
describe in the [installation manual V06](alphaess_manual_inverter_smile_g3_t4_t15.pdf) or on
[docs.alphaess.com](https://docs.alphaess.com/) (checked 2026-12-02). This page collects what the
[register parameter list](alphaess_modbus_register_parameter_list.pdf), the manuals and measurements on the tested
setup show about each one. The tested setup is a SMILE-G3-T10 with a Back-up Box PLUS as its grid meter, on a
3-phase 3x25A connection with a Dutch smart meter (see
[System Configuration](../README.md#%EF%B8%8F-system-configuration)).

Most of these fields are grayed out in the end-user view: only the installer account can change them.

---

## Inverter Settings

| Setting | Register | What it does | Tested setup |
| --- | --- | --- | --- |
| Safety | - | The grid code. | EN50549. Installer only. |
| Installation Mode | `0x0805` System mode (1 AC, 2 DC, 3 Hybrid), `sensor.alphaess_system_mode` | DC: the PV array is on the inverter's own PV inputs. AC: a separate PV inverter. Hybrid: both. | DC; `0x0805` reads 2. |
| AC-Coupled PV Capacity | `0x0803` PV Capacity of Grid Inverter (W), `sensor.alphaess_pv_capacity_of_grid_inverter` | The kWp of a separate PV inverter. | 0: no separate PV inverter. |
| DC-Coupled PV Capacity | `0x0801` PV Capacity Storage (W), `sensor.alphaess_pv_capacity_storage` | The kWp of the PV array on the inverter's PV inputs. "Storage" in the register name means the storage (hybrid) inverter, as opposed to the separate grid inverter of `0x0803`, not the battery. The Max Feed to Grid percentage (`0x0800`) is a share of it. The battery sits on its own battery port (BAT+/BAT-), not on a PV input, and has its own read-only register, `0x0119` Battery capacity. | Held 18.6, the battery's kWh, instead of the array's 10.8 kWp; corrected to 10800 W over Modbus, after which the app showed 10.8 as well. Check that it shows your array, not your battery. Where the app field is installer only, `modbus.write_register` with address 2049 (`0x0801`) and value `[0, <watts>]` writes it. |
| Specification of grid side circuit breaker of storage system | - | The rating of the breaker on the inverter's grid-side AC cable, not the main connection fuse. The inverter keeps its grid charging plus the backup circuit's current below this rating minus 2 A (manual V06, "Electrical Connection"). | 32 A, the manual's recommendation for a T10, whose grid side carries at most 21.7 A; not checked against the installed breaker. The 3x25A main connection fuses are a different protection. |
| The three phases are unbalanced | Likely `0x0811` Three phase unbalance mode enable (0 off, 1 on); `0x0574` Three unbalance en reports it. Unverified. | Lets the inverter put out different power on each phase. See [below](#the-three-phases-are-unbalanced). | Off. |
| Phase sequence reversal | - | Not documented. | On, set by the installer; the inverter's and the grid meter's phase voltages match phase by phase. Leave it as set. |
| Pv Meter Reversed | - | Reverses the PV meter's direction. | Off; no PV meter flow in DC mode. |
| Grid Meter Reversed | - | Reverses the grid meter's direction. | Off. `sensor.alphaess_power_grid` reads positive while importing, as this integration expects. |
| Battery-free mode | - | Not documented; the manual's "Battery Ready" scenario runs the inverter as a PV inverter before a battery is fitted. | Off. |
| Apparent Power Enable | - | Not documented. | Off. |
| Shadow Scan | - | Not documented. On other inverters such a scan sweeps the MPPT range to find the best point on a partly shaded string. | Off. Worth a try only for a string that is shaded part of the day. |

## Other Settings

| Setting | Register | What it does | Tested setup |
| --- | --- | --- | --- |
| EMS display language | - | The language of the EMS display. | English. |
| BackupBox Ready | - | The app's tip: "Currently, only some models are supported. If the system is installed with BackupBox but not used as a grid meter, it is recommended to enable it." | Off: the Back-up Box PLUS is the grid meter. |
| Enable Vpp Scheduling | - | Lets a virtual power plant schedule the battery. | On: a supplier VPP dispatches the battery, and Home Assistant's [VPP Mode](../README.md#-vpp-mode-external-control) helper is on. |
| Sunspec enable | `0x07F0` Sunspec Modbus (high byte: enable; low byte: device address) | SunSpec Modbus for third-party controllers. | Off. This integration reads AlphaESS's own register map, and the same register also sets a Modbus device address. |
| EPO | `0x0710` EMS DI0 reports "EPO, Battery MOS" | The input for an external Emergency Power Off button, which shuts down the inverter and the battery (manual V06, "Electrical Connection"). | Off; only with an EPO button wired. |

Manual V06 also adds a P1 meter reader as a grid meter type (AlphaESS app 6.4.3 and up, section 8.11). Whether the
grid meter registers (`0x0010` onward) fill with a P1 reader is untested.

---

## The three phases are unbalanced

### What it does

With the toggle off, the inverter puts out the same power on each phase. With it on, it can put out different power
per phase, so that each phase's grid flow is cancelled on its own. The
[datasheet](alphaess_datasheet_inverter_smile_g3_t4_t10.pdf) claims "Capable of 150% Unbalancing per Phase": up to
5 kW (21.7 A) on one phase of a T10, the Max. Output Current the 2024 manual gave. Manual V06 lists 14.5 A, a third of
10 kW. AlphaESS documents the feature only for its commercial systems
([Three-Phase Imbalance Control](https://docs.alphaess.com/apps/alphaess-app/commercial/advanced-settings.html)),
where it "regulates the current or power of each phase independently" within limits the installer sets. Nothing says
how it behaves while a VPP or a dispatch command controls the battery.

### Measured on the tested setup

One week, 2026-11-25 to 2026-12-02, toggle off, from `sensor.alphaess_power_phase_a_grid`, `..._b_grid` and
`..._c_grid` (positive = import):

| Phase | Mean | Imported | Exported |
| --- | --- | --- | --- |
| L1 | +690 W | 119.7 kWh | 3.8 kWh |
| L2 | +1463 W | 251.7 kWh | 6.1 kWh |
| L3 | 0 W | 32.0 kWh | 32.0 kWh |

One phase imported more than 50 W while another exported more than 50 W 42.5% of the time. The inverter's three
phases (`sensor.alphaess_power_inverter_l1` to `l3`) carried the same power. Per day, the energy that flowed out on one
phase and back in on another never reached either meter:

| Day | Export, per phase | Export, netted | AlphaESS grid meter | Grid operator's meter | Import, per phase | Import, netted | AlphaESS grid meter | Grid operator's meter |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-11-26 | 8.24 kWh | 0.58 kWh | 0.51 kWh | 0.50 kWh | 67.1 kWh | 59.4 kWh | 58.8 kWh | 59.8 kWh |
| 2026-11-27 | 6.25 kWh | 0.22 kWh | 0.10 kWh | 0.02 kWh | 50.2 kWh | 44.2 kWh | 43.7 kWh | 44.3 kWh |
| 2026-11-28 | 3.78 kWh | 0.37 kWh | 0.33 kWh | 0.31 kWh | 74.8 kWh | 71.4 kWh | 70.8 kWh | 71.9 kWh |
| 2026-11-29 | 6.91 kWh | 0.13 kWh | 0.04 kWh | 0.01 kWh | 56.4 kWh | 49.6 kWh | 49.0 kWh | 49.9 kWh |
| 2026-11-30 | 3.76 kWh | 0.33 kWh | 0.28 kWh | 0.25 kWh | 43.2 kWh | 39.8 kWh | 39.4 kWh | 40.0 kWh |

"Per phase" adds up each phase's own export or import; "netted" sums the three phases first (5-second samples). The
AlphaESS grid meter column is the daily change of `sensor.alphaess_total_energy_feed_to_grid_meter` and
`sensor.alphaess_total_energy_consumption_from_grid_meter`; the grid operator's figures come from the energy
supplier's daily data. Both meters register the netted figures.

### Why a Dutch bill does not change, also after 2027

- The Dutch Smart Meter Requirements of Netbeheer Nederland,
  [DSMR v4.2.3 Main](https://www.netbeheernederland.nl/sites/default/files/2024-02/dsmr_v4.2.3_final_main.pdf)
  (page 29), DSMR-M 4.3.27: "Poly-phase E meter shall use the Ferraris method in which both energy directions of the
  3 phases are summed and depending of the results, stored in a "+" or "-" register." The requirement dates from
  November 2007.
- DSMR-M 4.5.20 (page 66): the meter registers its 15-minute readings "from the total consumption and delivery
  registers", so the quarter-hour data of a dynamic contract are phase-summed too.
- The end of net metering (saldering) on 2027-01-01 stops subtracting the export register from the import register
  over the billing period. It does not change how the meter fills them.

### Turning it on

- **No billing gain** where the meter nets the phases, as above.
- **Unknown behavior under a VPP or dispatch control.** If per-phase limits cut the total, the battery could deliver
  less than the controller asks for.
- **More current on one inverter phase,** up to 21.7 A on a T10; the breaker the manual recommends is sized for it.
- **Less load on the busiest phase's main fuse and on the neutral.** On the tested setup L2 went above 25 A for
  1.1 minutes in that week, in bursts of 5 to 10 seconds, so this hardly matters there.

The toggle stays off on the tested setup. Outside the Netherlands, check whether your meter nets the phases: compare a
day of the per-phase sums with the export your meter registered. Where a meter registers each phase separately, the
toggle can cut the billed import and export.
