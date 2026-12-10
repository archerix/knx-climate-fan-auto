# KNX climate: automatic fan mode for fan-coil units

Proposed changes to [xknx](https://github.com/XKNX/xknx) and the
[Home Assistant KNX integration](https://github.com/home-assistant/core/tree/dev/homeassistant/components/knx).
They let a KNX climate entity show and set the **automatic fan mode** of fan-coil thermostats.
A second change accepts **DPT 5.100 (fan stage)** for the fan speed.

The changes are not part of xknx or Home Assistant yet. The code lives on forks of the official
repositories, one branch per change, each a single commit on top of the official code.

| Change | Branch | Diff against official |
|---|---|---|
| **A**: xknx `Climate`: fan auto/manual object | [archerix/xknx `climate-fan-auto`](https://github.com/archerix/xknx/tree/climate-fan-auto) | [compare](https://github.com/XKNX/xknx/compare/main...archerix:xknx:climate-fan-auto) |
| **B**: HA KNX climate: DPT 5.100 fan stage | [archerix/core `knx-climate-fan-stage`](https://github.com/archerix/core/tree/knx-climate-fan-stage) | [compare](https://github.com/home-assistant/core/compare/dev...archerix:core:knx-climate-fan-stage) |
| **C**: HA KNX climate: fan auto/manual object | [archerix/core `knx-climate-fan-auto`](https://github.com/archerix/core/tree/knx-climate-fan-auto) | [compare (on top of B)](https://github.com/archerix/core/compare/knx-climate-fan-stage...knx-climate-fan-auto) |

The same commits are in [`patches/`](patches) as `git format-patch` files.

## The problem

Fan-coil room thermostats have two fan objects:

| Object | DPT | Meaning |
|---|---|---|
| Fan speed (+ status) | 5.010 / 5.100 / 5.001 | The current fan speed |
| Fan auto/manual (+ status) | 1.003 | `1`: the thermostat chooses the speed. `0`: the set speed is held. |

The thermostats come from Zennio, MDT, ABB, Gira, Theben and others.

The KNX climate entity only knows the fan speed. To get the automatic mode into Home Assistant,
users map the auto/manual object as something it isn't:
- **fan swing**, which shows a meaningless swing control;
- **controller mode**, which has the wrong DPT, so the thermostat shows as off while it heats.

The existing `fan_zero_mode: auto` doesn't solve this either. It doesn't switch anything: it only renames fan speed `0`, which suits AC
gateways where speed 0 means "auto".

The UI also refused DPT 5.100. Many thermostats and ETS projects use 5.100 for the fan speed, and the panel showed
"DPT 5.100 is incompatible with this field's expected DPTs".

## What changes for the user

With a fan auto object configured, the fan modes become `auto` plus the configured speeds:

| `fan_max_step` | Without fan auto (unchanged) | With fan auto |
|---|---|---|
| 3 | off/auto, low, medium, high | **auto**, low, medium, high |
| 2 | off/auto, low, high | **auto**, low, high |
| 1 | off/auto, on | **auto**, on |
| N, steps | off/auto, 1 … N | **auto**, 1 … N |
| N, percent (e.g. 0-10 V fan) | off/auto, x % … | **auto**, x % … |

- **Selecting `auto`** writes `1` to the fan auto object. The thermostat then picks the speed.
- **Selecting a speed** first writes `0` (manual), then the speed. Otherwise the thermostat would overrule the speed straight away.
- **The state** follows the status object. Fan auto on shows as `auto`; manual shows as the reported speed.
- **No speed `0` mode.** These thermostats stop the fan only when they are off, so "on with speed 0" isn't a mode to offer. If a thermostat reports manual with speed 0, the fan mode is shown as unknown.
- **`fan_zero_mode` stays** for AC units without an auto object. It is ignored when a fan auto object is set.
- **Without a fan auto object** nothing changes.

### Configuration

YAML:

```yaml
knx:
  climate:
    - name: "Office"
      temperature_address: "1/2/1"
      target_temperature_address: "1/2/2"
      target_temperature_state_address: "1/2/3"
      fan_speed_address: "1/2/12"
      fan_speed_state_address: "1/2/13"
      fan_speed_mode: step
      fan_max_step: 3
      fan_auto_address: "1/2/9"         # new, DPT 1
      fan_auto_state_address: "1/2/10"  # new, DPT 1
      fan_auto_invert: false            # new, true if 0 = automatic
```

In the KNX panel's **Fan** section, the fields are labelled by the kind of device they are for:

| Field | For | Description in the panel |
|---|---|---|
| Fan speed (Percent / Steps / **Fan stage**) | all | DPT of the speed object; 5.100 is new |
| Fan steps | all | number of speeds |
| **Fan auto/manual (fan-coil units)** | fan-coil | adds `auto`; choosing a speed switches to manual; speed 0 isn't offered |
| **Invert fan auto/manual (fan-coil units)** | fan-coil | only if `0` means automatic |
| Zero fan speed mode (AC units) | AC | what speed 0 means (`Auto` / `Off`); ignored when fan auto is set |

## How it was done

### A: xknx

[`xknx/devices/climate.py`](https://github.com/XKNX/xknx/compare/main...archerix:xknx:climate-fan-auto):
- `Climate` gets a `fan_auto` remote value: a `RemoteValueSwitch`, the same type as the swing objects.
- New constructor arguments: `group_address_fan_auto`, `group_address_fan_auto_state` and `fan_auto_invert`.
- New methods: `set_fan_auto(bool)` and the property `current_fan_auto`.
- The object is part of the device's remote values, so state reading, passive addresses and `__str__` work as for every other object.
- Docs (`docs/climate.md`) and the changelog are updated.

### B: Home Assistant, fan stage

- `ConfClimateFanSpeedMode` gets `FAN_STAGE = "5.100"`.
- 5.100 has the same encoding as 5.010 (an unsigned byte), so it is handled in step mode.
- The fan speed and fan steps descriptions now explain the three DPTs.

### C: Home Assistant, fan auto

| Layer | Change |
|---|---|
| YAML schema (`schema.py`, `const.py`) | `fan_auto_address`, `fan_auto_state_address`, `fan_auto_invert` |
| UI schema (`storage/entity_store_schema.py`) | `ga_fan_auto` (valid DPTs 1.001, 1.002, 1.003), `fan_auto_invert`; placed before `fan_zero_mode` |
| Entity (`climate.py`) | builds the fan mode list, maps state ↔ mode, writes auto first and then the speed |
| Texts (`strings.json`) | labels and descriptions as in the table above; the section text now mentions fan-coil units |

The speed list is the one the integration already builds from `fan_max_step` and the speed DPT.
The change only replaces the zero entry with `auto`, so every existing speed mapping
(three named speeds, N steps, percent) keeps working.

## Tests

| Repository | Tests | Result |
|---|---|---|
| xknx | climate fan auto, inverted, not configured, `__str__` | full suite: 7836 passed; `prek` checks pass |
| core | fan auto (normal and inverted), 5-step and percent speeds with fan auto, UI create with fan auto, DPT 5.100 via UI, schema snapshot | `tests/components/knx`: 1067 passed, 1 failed (see below); ruff clean |

- **The core tests run against xknx with change A.** Core still pins xknx 4.1.1, so C needs an xknx release with A first.
- **The one failure**, `test_knx_get_schema[sensor]`, isn't caused by these changes. xknx `main` already has DPT 20.011, which the pinned 4.1.1 lacks. The snapshot updates with the next xknx bump in core.
- **Real hardware:** the changes have been running in a Home Assistant 2026.12.1 installation with three fan-coil thermostats (fan auto 1.003, fan speed 5.100, 3 steps). They are installed there as a custom build of the KNX integration with these patches.

## Trying it

Apply the patches to a checkout of the official repositories:

```bash
git -C xknx am /path/to/patches/xknx/*.patch   # A
git -C core am /path/to/patches/core/*.patch   # B, then C
```

For a running Home Assistant, before an official release, you can install the KNX integration as a custom component:
1. Copy `homeassistant/components/knx` of your Home Assistant version to `custom_components/knx`.
2. Apply B and C.
3. Add a `version` to `manifest.json`.
4. Bundle xknx's patched `Climate` with it, since Home Assistant installs the unpatched xknx.

A custom component replaces the built-in KNX integration. Remove or rebuild it on every Home Assistant update.

## Upstreaming order

1. Discuss with the KNX maintainers.
2. Open A (xknx) as a pull request; the maintainers release it and bump xknx in Home Assistant.
3. Open B any time; it doesn't need A.
4. Open C after the bump.
5. Add the docs for the new YAML options to home-assistant.io.

Open question: does the KNX Information Model (FB 399, room temperature controller) have a datapoint for
the fan auto object? If so, it should be added to the UI address suggestions (`dpa_write` / `dpa_state`).

## License

The changes are contributions to xknx (MIT) and Home Assistant (Apache-2.0) and follow those licenses.
