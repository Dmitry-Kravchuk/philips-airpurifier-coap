# Fork notes: Philips AMF970 (Air Performer 4in1)

Working notes for this fork (`Dmitry-Kravchuk/philips-airpurifier-coap`, upstream `kongo09`).

## Status

- `5a34b13` refactor: `UNAVAILABLE_LIGHTS` / `UNAVAILABLE_SELECTS`. `light.py` and `select.py`
  aggregate `AVAILABLE_*` over the class MRO, so a subclass could not drop an inherited entity.
- `12da923` feat: `PhilipsAMF970(PhilipsAMF870)`:
  - light `NEW2_DISPLAY_BACKLIGHT3` (`D03105`); inherited `D0312D` backlight removed
  - select `NEW2_HEATING_HUMIDIFICATION` (`D0310A#3`): fan / circulation / heating / purification+humidification
  - humidifier `NEW2_HUMIDITY_TARGET3` (`D03128#3`): switches `D0310A` between 2 and 4, target 40–70 %, step 5

Not yet verified in a real Home Assistant instance; no pytest run.

## Device protocol (verified on a real AMF970/10, firmware 1.2.7)

| Key | Meaning |
|---|---|
| `D03102` | power 0/1 |
| `D0310A` | function: 1 fan, 2 purification/circulation, 3 heating, **4 purification + humidification** |
| `D03125` | current humidity |
| `D03128` | target humidity (writable) |
| `D03105` | backlight, 101 = auto (no `D0312D` on this model) |
| `D0312B` | stays 0 even while humidifying, so not usable as an indicator |
| `D03240` | -16128 while humidifying, 0 otherwise; meaning unknown (maybe empty water tank) |

- Verified writes: `aioairctrl -H <ip> set -I D0310A=4`, `D0310A=2`, `D03128=<n>`.
- The device accepts any `D03128` value (30, 80…) without validation; the 40–70 range is our choice,
  the app's real limits are unknown.
- Turning humidification off in the Philips app sets `D0310A` 4→1 (fan), but 2 also works.
- `status-observe` delivered almost no pushes; poll `status --json` to capture changes.

## Local dev tips (macOS)

- `.venv` (gitignored) has `aioairctrl` and `ruff`. HA tests need Linux, so use the devcontainer.
- zsh `echo` expands `\n` inside JSON (key `D03R81`); write raw output to files and parse with
  `json.loads(..., strict=False)`.
- `ruff format --check` already fails on upstream master (`const.py`, long lambda ~line 721).

## Installing the fork in Home Assistant

1. Remove the original kongo09 integration (same domain `philips_airpurifier_coap`): delete the
   device under Settings → Devices & services, remove it in HACS, restart HA.
2. HACS → ⋮ → Custom repositories → `https://github.com/Dmitry-Kravchuk/philips-airpurifier-coap`, type Integration.
3. Download, restart HA, add the device by IP.
