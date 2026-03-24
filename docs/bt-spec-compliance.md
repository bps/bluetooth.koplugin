# Bluetooth spec compliance audit

## Relevant specifications

- **Bluetooth Core Specification v5.x** — GAP, HCI, L2CAP, SDP
- **HID Profile (HID-P) v1.1** — Bluetooth Classic HID
- **HID over GATT Profile (HOGP) v1.0** — BLE HID
- **BlueZ D-Bus API** (freedesktop.org) — the API surface we use

## Analysis by feature

### 1. Reconnection via discovery polling ⚠️

**What we do:** Run `StartDiscovery` / `StopDiscovery` in a loop to trigger reconnection of a bonded HID device.

**What the spec says:** Per the HID Profile spec (§5.2.3 "HID Reconnect"), a bonded HID device initiates reconnection by *paging* the host (BR/EDR) or sending a connection request (BLE). The *host* does not need to be in discovery mode — it only needs to have its Bluetooth controller powered on and in connectable mode (page scan enabled). Discovery (inquiry scan) is a separate mechanism for *finding new devices*, not for accepting connections from bonded ones.

**What's actually happening:** The MTK Bluedroid stack appears to not enable page scan by default after power-on, or does not auto-accept incoming L2CAP connections from bonded HID devices unless discovery is running or `Connect` is explicitly called. This is a **stack-level deviation from the spec** — standard BlueZ on Linux desktops accepts HID reconnections from bonded devices without discovery.

**Verdict:** Our workaround is correct given the stack's behavior, but the *need* for it indicates a Bluedroid bug. The 60-second timeout is a reasonable trade-off between usability and power. No spec violation on our end — we're just compensating for the stack.

**Possible improvement:** Instead of cycling discovery, try setting the adapter to connectable mode explicitly:
```
org.bluez.Adapter1.Connectable = true
```
This might enable page scan without the power cost of full inquiry scan. Worth testing, but may not be supported by MTK Bluedroid.

### 2. Setting Trusted before connect ✅

**What we do:** Set `org.bluez.Device1.Trusted = true` before calling `Connect`.

**What the spec says:** "Trusted" is a BlueZ concept, not a BT spec concept. In the BT spec, bonding (pairing with key storage) is what establishes trust. BlueZ's `Trusted` property controls whether the stack auto-accepts service-level connections from the device without user confirmation. Setting it to `true` for a bonded device is the correct behavior — it tells the stack to accept HID profile connections automatically.

**Verdict:** Correct. This is the right thing to do for a HID device.

### 3. Connect flow (discovery → trust → connect → verify) ✅

**What we do:** In `connectToDevice`, we: discover (2s), resolve device by MAC, set Trusted, call `Device1.Connect`, verify `Connected` property.

**What the spec says:** The `Connect` D-Bus method triggers the stack to establish an ACL link and connect all profiles (including HID). This is the standard BlueZ/Bluedroid API usage. Verification via the `Connected` property is correct.

**Verdict:** Correct. The 2-second discovery before connect is unnecessary per spec (the device should already be in the object manager if it's bonded), but harmless and helps with the MTK stack's quirks.

### 4. Turning BT off before suspend ⚠️

**What we do:** Call `BluedroidManager1.Off` before the kernel suspends, then `BluedroidManager1.On` + `Connect` after resume.

**What the spec says:** The BT spec defines *sniff mode* and *park mode* for low-power states that maintain the ACL link. A well-implemented stack should put the radio into a low-power mode during system suspend and resume the connection afterward. The HCI spec (§7.2.2) defines `HCI_Write_Scan_Enable` for controlling page/inquiry scan independently.

**What's actually happening:** The MTK kernel driver doesn't implement proper suspend/resume for the BT radio. Instead of entering sniff mode, it holds a wakelock that prevents system suspend entirely. Our workaround of fully powering off BT is a **correct mitigation** for a driver bug, but it means the HID device must fully reconnect after every suspend cycle rather than resuming an existing link.

**Verdict:** Our workaround is the right thing to do given the broken driver. The reconnect-after-resume flow (on → poll → connect) correctly re-establishes the link.

### 5. Opening all uhid input devices ✅

**What we do:** Open every `/dev/input/eventN` whose sysfs symlink contains `uhid`.

**What the spec says:** This is a Linux kernel implementation detail, not a BT spec issue. The HID Profile spec says the host should create an application-level interface for each HID report descriptor collection. The kernel correctly creates multiple input devices for a multi-collection HID descriptor (keyboard + consumer + system). Opening all of them is the correct approach for a host application that wants to receive all input.

**Verdict:** Correct.

### 6. Multiple Connect calls and "InProgress" errors ⚠️

**What we observed:** Rapid concurrent `Device1.Connect` calls cause `org.bluez.Error.InProgress` errors and can wedge the D-Bus daemon.

**What the spec says:** L2CAP connection establishment is a stateful process. The BT spec (Core Spec §4.1) defines connection state machines that don't support overlapping connection attempts to the same device. The BlueZ D-Bus API correctly rejects concurrent Connect calls with `InProgress`.

**Verdict:** Our current code correctly avoids concurrent Connect calls (the poller only uses discovery, not Connect). The earlier bug where background Connect calls piled up was a violation of the API contract and has been fixed.

### 7. Discovery scan power impact ✅

**What we do:** Run 3-second discovery scans in a ~7-second loop for up to 60 seconds.

**What the spec says:** Inquiry scan (discovery) requires the radio to be in active receive mode, scanning all 79 channels. This draws significantly more power than idle/sniff mode. The BT spec doesn't specify duty cycle limits, but the HCI spec allows configuring inquiry scan window and interval.

**Verdict:** The 60-second timeout is a reasonable trade-off. During active scanning, power draw is elevated but bounded. The scan stops as soon as the device connects.

## Summary

| Feature | Spec compliance | Notes |
|---|---|---|
| Discovery-based reconnect | ⚠️ Workaround | MTK stack doesn't accept HID reconnections without it |
| Trusted property | ✅ | Correct BlueZ API usage |
| Connect flow | ✅ | Standard BlueZ/Bluedroid pattern |
| Suspend BT off/on | ⚠️ Workaround | MTK driver doesn't implement proper suspend |
| Open all uhid devices | ✅ | Correct for multi-collection HID |
| No concurrent Connects | ✅ | Fixed, now uses discovery only |
| Scan timeout | ✅ | 60s is reasonable |

## Recommendations

1. **Try `Adapter1.Connectable`** — if MTK Bluedroid supports it, enabling connectable mode (page scan) without full discovery would use less power and be more spec-correct for accepting HID reconnections.

2. **Consider sniff subrating** — if the MTK stack ever gets proper suspend support, using sniff mode instead of full disconnect would let the HID link survive suspend/resume without reconnection overhead.

3. **The discovery workaround is solid** — it's the least invasive way to get reconnection working on a stack that doesn't do it automatically. The 60-second timeout and single-attempt model are both sensible.
