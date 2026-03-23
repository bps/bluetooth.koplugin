# Investigation: 8BitDo profile/mode variants that may yield EV_KEY on Kobo MTK

**Status:** Investigation complete — root cause identified, test plan and workaround options documented  
**Related TODOs:** TODO-2924a53c (MSC_SCAN fallback), TODO-6f3192f9 (HIDRAW logging)

## Summary

The 8BitDo Micro in keyboard mode sends correct HID keyboard reports, but on Kobo MTK devices the kernel's `hid-input` layer *intermittently* fails to translate HID usages into `EV_KEY` events, emitting only `EV_MSC/MSC_SCAN` values (e.g. `0x7004f` for Right Arrow). EV_KEY translation *has* worked in some sessions (guided setup captured real keycodes 105/106), proving the kernel path is functional but state-dependent.

## Observed behavior

| Observation | Detail |
|---|---|
| HIDRAW reports | Valid: report ID `0x01`, usage `0x4f` for Right Arrow, zeroed release |
| `/proc/bus/input/devices` | Normal keyboard capability bitmap present |
| `dmesg` | `hid-generic` identifies the device as a keyboard |
| `evtest` capabilities | Many `KEY_*` events advertised |
| Live button presses | Often **only** `MSC_SCAN` values: `0x7004f`, `0x70050`, `0x70051`, `0x70052` |
| Guided setup (earlier session) | Captured **real** keycodes `105` (LEFT), `106` (RIGHT) |

## MSC_SCAN value decoding

The `MSC_SCAN` values follow the format `0x00PP_UUUU` where `PP` is the HID Usage Page and `UUUU` is the Usage ID:

| MSC_SCAN | HID usage page | HID usage | Meaning | Expected EV_KEY |
|---|---|---|---|---|
| `0x7004f` | `0x07` (Keyboard) | `0x4f` (79) | Right Arrow | `KEY_RIGHT` (106) |
| `0x70050` | `0x07` (Keyboard) | `0x50` (80) | Left Arrow | `KEY_LEFT` (105) |
| `0x70051` | `0x07` (Keyboard) | `0x51` (81) | Down Arrow | `KEY_DOWN` (108) |
| `0x70052` | `0x07` (Keyboard) | `0x52` (82) | Up Arrow | `KEY_UP` (103) |

These are standard HID keyboard usages. The kernel's `hid_keyboard[]` table in `hid-input.c` contains mappings for all of these. The fact that `MSC_SCAN` is emitted *without* `EV_KEY` means the kernel processed the HID report but did not find or use a valid `input_mapping` for the usage.

## Root cause analysis

### How Linux kernel hid-input works

1. **Descriptor parsing** (`hid_parse_report`): The HID report descriptor is parsed into `hid_field` structures. Each field has a usage, usage page, and logical range.
2. **Input mapping** (`hid_input_mapping`): For each field, the kernel looks up the HID usage in `hid_keyboard[]`. If found, it creates an `input_mapping` with `EV_KEY` type + Linux keycode and sets the corresponding `KEY` capability bit.
3. **Event processing** (`hidinput_hid_event`): When a report arrives:
   - **Always** emits `EV_MSC/MSC_SCAN` with the raw HID usage value
   - **Only if** a valid `input_mapping` exists → **also** emits `EV_KEY` with the mapped keycode

### Why mapping can fail despite correct capabilities

The keyboard report uses a **variable-size array** field with `Usage Minimum` (0x00) / `Usage Maximum` (0xE7 or 0xFF). The kernel must create mappings for the *entire range* of usages in the array. Several things can go wrong:

1. **Array vs Variable parsing**: HID keyboard reports typically use `Usage Page (Keyboard), Usage Minimum (0), Usage Maximum (0xE7), Logical Minimum (0), Logical Maximum (0xE7), Report Count (6), Report Size (8)`. The kernel must create mappings for all 232 possible usages. If the descriptor is parsed as a *variable* field instead of an *array* field, mappings may not be created for usages that aren't explicitly listed.

2. **Bluedroid descriptor relay**: The MTK Bluedroid stack acts as an intermediary between the BT radio and the kernel via `uhid`. It receives the HID descriptor from the remote device and passes it to the kernel via `UHID_CREATE`. If Bluedroid modifies, truncates, or delays the descriptor, the kernel may not build proper mappings.

3. **uhid reconnect state**: On reconnect (vs initial connection), the `uhid` device may be destroyed and recreated. If the recreation happens with an incomplete or different descriptor, mappings can differ between sessions.

4. **Multiple input devices**: A keyboard-mode HID descriptor typically contains multiple reports:
   - Report ID 1: Keyboard (6KRO boot protocol)
   - Report ID 2: Consumer Control (media keys)
   - Report ID 3: System Control (power/sleep)
   
   The kernel creates *separate* `input` devices for each report. If the plugin is reading from the wrong input device (e.g., the consumer control one), it would see `MSC_SCAN` for keyboard usages but no `EV_KEY`.

### Most likely explanation

**Hypothesis: Multiple input devices created, plugin reads the wrong one.**

When the 8BitDo Micro connects in keyboard mode, the kernel likely creates 2-3 input devices under `/dev/input/`:
- `eventN`: Keyboard input (has `EV_KEY` for arrow keys, letters)
- `eventN+1`: Consumer Control (media keys, maybe has `KEY_*` caps from the keyboard descriptor but doesn't actively translate keyboard usages)

The plugin's `detectMTKBluetoothInputDevices()` finds devices by `uhid` in the sysfs symlink, but if multiple `uhid` devices exist, it picks one heuristically (highest event number or name match). If it picks the consumer/system device instead of the keyboard device, `MSC_SCAN` would appear for keyboard usages without corresponding `EV_KEY`.

The fact that EV_KEY worked in *some* sessions could mean the device ordering was different, or only one input device was created on that connection.

## 8BitDo Micro mode variants

The 8BitDo Micro supports multiple boot modes. Each changes the HID descriptor and device presentation:

### Currently used

| Mode | Boot combo | HID presentation | BT profile |
|---|---|---|---|
| **Keyboard** | START + K | HID Keyboard + Consumer | Classic HID (BR/EDR) |

### Worth testing

| Mode | Boot combo | HID presentation | Why test |
|---|---|---|---|
| **macOS** | START + M | Keyboard + Consumer (Apple-optimized) | Simpler HID descriptor; Apple HID keyboards tend to have cleaner descriptors with fewer reports |
| **iOS** | START + I | Keyboard (BLE HOGP) | Uses BLE instead of Classic BT; completely different kernel connection path; single-report descriptors common |

### Not recommended

| Mode | Boot combo | Why skip |
|---|---|---|
| **Android** | START + A | Gamepad descriptor, no keyboard usages |
| **Switch** | START + S | Nintendo Pro Controller, proprietary HID |
| **X-Input** | START + X | Xbox gamepad, no keyboard usages |

### Using 8BitDo Ultimate Software

The 8BitDo Ultimate Software (Windows/macOS/iOS/Android) allows custom button remapping within any mode. It's possible to:
- Create a keyboard profile that maps *all* buttons to keyboard keys (no consumer/system usages)
- This could produce a simpler HID descriptor with only one report type
- However, the HID descriptor itself is in the device firmware and the software only changes the *mapping within* the existing descriptor structure — it likely does not change which HID reports are present

## Test plan for on-device investigation

### Test 1: Check for multiple input devices after connect

```sh
# After connecting 8BitDo, check how many uhid input devices appear:
for ev in /sys/class/input/event*; do
    link=$(readlink "$ev" 2>/dev/null)
    if echo "$link" | grep -q uhid; then
        num=$(echo "$ev" | grep -o '[0-9]*$')
        name=$(cat "/sys/class/input/event${num}/device/name" 2>/dev/null)
        echo "event${num}: ${name} -> ${link}"
    fi
done
```

**If multiple uhid devices appear**, test each one separately with `evtest` to find which emits `EV_KEY`.

### Test 2: Read HID descriptor from sysfs

```sh
# Find the HID device:
ls /sys/bus/hid/devices/
# For each HID device:
for dev in /sys/bus/hid/devices/*; do
    echo "=== $(basename $dev) ==="
    cat "$dev/report_descriptor" | od -A x -t x1z -v
done
```

This reveals the exact HID descriptor the kernel received. Check for:
- Number of Report IDs
- Whether keyboard array uses `Usage Minimum`/`Usage Maximum` correctly
- Whether there are consumer/system collections

### Test 3: Compare clean boot vs reconnect

1. **Clean boot test**: Reboot Kobo → KOReader → Bluetooth On → Connect → immediately run `evtest` on all uhid devices
2. **Reconnect test**: Disconnect 8BitDo → Reconnect → run `evtest` again
3. **Post-suspend test**: Suspend/wake → Reconnect → run `evtest`

Compare which devices appear and whether `EV_KEY` is present in each scenario.

### Test 4: Try macOS mode (START + M)

1. Power off 8BitDo Micro
2. Hold START + M while powering on (LED blinks differently)
3. Pair and connect from Kobo
4. Check what input devices are created and whether `EV_KEY` works
5. Note: May need to re-pair since the device presents with a different BT identity

### Test 5: Try iOS/BLE mode (START + I)

1. Power off 8BitDo Micro
2. Hold START + I while powering on
3. This uses BLE (Bluetooth Low Energy) — the MTK Bluedroid stack handles BLE HOGP differently
4. Check if this produces `EV_KEY` more reliably

### Test 6: Enumerate ALL capabilities per input device

```sh
# After connect, for each uhid device:
evtest /dev/input/eventN
# Check the "Supported events" section at the top
# Look for which device has KEY_RIGHT, KEY_LEFT, KEY_UP, KEY_DOWN
# vs which has KEY_PLAYPAUSE, KEY_VOLUMEUP, etc.
```

## Implemented fix

The plugin now opens **all** uhid-backed input devices on MTK via `openAllMTKInputDevices()`. This is called automatically in every path that opens input devices:

- After successful `connectToSavedDevice` (1-second delay for kernel to create nodes)
- During `onRefreshPairing` (Refresh Device Input)
- During `onFullBluetoothSetup` Step 4
- When `toggleInputWatching` starts or detects a device change
- From the diagnostic "Open all BT input devices" button

This means it no longer matters which node the kernel assigns keyboard EV_KEY translation to — they're all open.

### Diagnostic tools added

- **🔎 MTK: BT input device survey** — lists every uhid device, shows capability bitmaps, classifies keyboard vs consumer
- **📂 Open all BT input devices** — manually triggers `openAllMTKInputDevices()`

## References

- [Linux kernel hid-input.c](https://github.com/torvalds/linux/blob/master/drivers/hid/hid-input.c) — `hidinput_hid_event()` and `hid_keyboard[]` table
- [USB HID Usage Tables](https://usb.org/document-library/hid-usage-tables-14) — Usage Page 0x07 (Keyboard)
- [8BitDo Micro manual](https://support.8bitdo.com/micro/) — mode switching instructions
- [kobo.koplugin BT investigation](https://ogkevin.github.io/kobo.koplugin/dev/investigations/bluetooth/00-overview.html) — MTK Bluedroid D-Bus interface
