# ps5-pro-fixes

Console-specific kernel fixes, curated from
[VivaLaVent/ps5-bazzite-deck](https://github.com/VivaLaVent/ps5-bazzite-deck)
(`patches/`, commit `ad6437b`).

Applied by `build_image.sh` for **every** distro, on both the fresh-clone and the
cached-kernel path. The stage is idempotent: a patch already in the tree is
skipped, so re-running a build is safe.

Do not add distro-specific things here. This directory is for fixes that belong
to the console itself.

---

## Included

### `0001-ps5-salina-xhci-burst.patch`

The Salina xHCI handler marked the host dying after 32 events in one pass, so a
normal burst stopped every device on `40:00.6` until reboot. The console's own
Bluetooth sits on that controller and a DualSense sends input reports
constantly, so when the poller falls behind, Bluetooth was gone until a restart.
Also returns `-ENODEV` instead of `ENODEV`, drops a `release_mem_region` for a
region that was never requested, and makes the poller's lock-busy message
`pr_debug` instead of `KERN_INFO` (it flooded the console and slowed the poller
further).

Applies cleanly to our 7.2.3 tree. Source: official ps5-linux-patches `1472828`
(#83).

### `0002-ps5-gpu-reset-guard.patch`

Keeps the full GPU reset off by default on PS5. The recovery check returns
early on GPUs without RAS, so the existing Cyan Skillfish exclusion was never
reached on PS5. Checks the PS5 default before that return; per-queue recovery
stays on, and a failed queue reset no longer escalates to the full reset, which
does not work on PS5 and takes the display down.

Without it a GPU hang produces `Ring gfx_0.0.0 reset failed` → `MODE1 reset` →
`GPU Recovery Failed: -110`, and the screen stays dead until a restart.

Applies cleanly. Source: official ps5-linux-patches `b33e7c5` (#81).

### `0003-ps5-bluetooth-pro.patch`

PS5 Pro MediaTek Bluetooth (`0e8d:3605`). Ported by hand to our 7.2.3 tree —
upstream's version is written against 7.3.5 plus rmux's tree and does not apply.

What it does:

- Binds only **interface 3**, which carries the HCI controller.
- ACL data goes to **bulk OUT `0x0d`**. `0x0b` accepts one transfer and then
  NAKs forever.
- Undoes the IF3 routing before setup (`cmdreq_type = USB_TYPE_CLASS`), sends
  the WMT function-on for IF3, then restores the routing, because setup re-runs
  on every power on.
- Same undo around shutdown, so the WMT function-off reaches wIndex 0.
- Skips the ISO interface claim, which has no usable endpoint on the Pro and
  breaks the following WMT handshake.
- Retries the first **HCI Reset** after a cold boot.
- `BTUSB_NO_AUTOSUSPEND`, so the controller is not suspended underneath the
  stack.

**Necessary but not sufficient on its own** — see `0006`.

### `0004-ps5-salina-xhci-keep-d0.patch`

The Salina xHCI does not return from runtime D3, and the console's Bluetooth
chip sits on that controller. When it suspends at runtime and does not come
back, Bluetooth is lost until a cold start.

```c
if (pci_choose_state(dev, PMSG_SUSPEND) == PCI_D0 ||
    (xhci->quirks & XHCI_PS5_SALINA_PHY))
        pm_runtime_get(&dev->dev);
```

Two `pm_runtime` checks. Our tree already defines and sets
`XHCI_PS5_SALINA_PHY`, so this is the only missing part. Source: official
ps5-linux-patches.

### `0005-ps5-btmtk-pro-always-download.patch`

Removes a bad shortcut that left the chip without firmware.

An uncommitted local hack in `btmtk.c` asked the chip "is firmware already
running?" before downloading. On the Pro the HCI function is on interface 3, so
that query reached the wrong function and returned a false `PATCH_DONE`. The
download was skipped, the controller never answered HCI Reset, and the USB core
reset it until it stopped enumerating.

Now gated on the Viola ID: the base PS5 keeps the GameOS-firmware workaround,
the Pro always downloads.

### `0006-ps5-btusb-viola-windex.patch` — **the actual fix**

Every HCI control URB was sent with `wIndex = 0`:

```c
/* before */  dr->wIndex = 0;
/* after  */  dr->wIndex = cpu_to_le16(...0e8d:3605 ? 3 : 0);
```

The Pro's HCI controller is function 2 on **interface 3**, so the controller
ignored every command sent to it. Symptoms, all from that one line:

```text
hci0: HW/SW Version: 0x00000000          firmware download discarded
hci0: Opcode 0x0c03 failed: -110         HCI Reset unanswered
usb 5-1: device reset changed ep0 maxpacket size!
usb 5-1: unable to enumerate USB device
```

`btusb_mtk_setup()` leaves `cmdreq_type` as
`USB_TYPE_CLASS | USB_RECIP_INTERFACE` on this chip, which is what enables the
route. Without `0006`, that assignment was a no-op.

This is the URB-level half of the IF3 routing that rmux's base `linux.patch`
carries and ours never had.

**Verified on hardware** (13.60 Pro, kernel `#6`):

```text
Controller B4:1F:4D:CB:B7:7C  ps5-linux  [default]
  Manufacturer 0x0046 (MediaTek), Version 0x0d, Powered yes
  UUIDs: A/V Remote Control, Handsfree AG, PnP, Audio Sink
bluetooth service   active, enabled
active scan         works, 3 devices found
controller          stays on the bus, no drop
```

### `0007-ps5-display-allow-non-stock-modes.patch`

Lets non-stock display modes through, so 75 Hz and 100 Hz appear instead of a
list capped at 60 Hz.

`isHdmiModeValid()` had two defects:

**1. Every non-stock EDID mode was rejected.**

```c
} else if (!isManualMode(mode)) {
        return false;
}
```

`isManualMode()` -> `isManualTiming()` demands

```c
mode->flags == (DRM_MODE_FLAG_PHSYNC | DRM_MODE_FLAG_NVSYNC)
```

A normal EDID mode carries `PHSYNC|PVSYNC`. Only the hand-built 1440p converter
timings use `PHSYNC|NVSYNC`. So anything from the EDID that was not one of the
stock VICs (1080p60, 1080p120, 2160p60) or a specific 1440p clock was thrown
away — 1080p75, 1440p75, 1080p100, all of it.

**2. A phantom 165 MHz TMDS ceiling.**

```c
if (mode->clock > (info->max_tmds_clock ?: 165000))
        return false;
```

`max_tmds_clock` is 0 when the sink has no HDMI VSDB, which is most monitors.
The `?:` then substituted 165 MHz and rejected anything above roughly 1080p60.

Fix: non-1440p modes now only need `isTimingValid()` (structurally sane), and
the TMDS ceiling applies only when the sink actually advertises one. The
1440p <= 297 MHz converter rule is unchanged.

Verified at the instruction level in the built kernel:

```text
165000 literal in isHdmiModeValid   0   (was the 165 MHz fallback)
isManualMode calls                  0   (was the reject path)
isTimingValid calls                 2   (new relaxed path)
```

---

## Status

All six apply cleanly to a pristine 7.2.3 + `linux.patch` baseline, and the
resulting kernel brings Bluetooth up on a PS5 Pro.

Rebuild the baseline the way the builder does, not incrementally — patching a
dirty tree corrupts it:

```bash
git -C work/linux checkout -- . && git -C work/linux clean -fd
git -C work/linux apply --exclude=Makefile /path/to/ps5-linux-patches/linux.patch
# then the six patches in order
```

## Deliberately NOT taken

These were reviewed and left out. In each case we already have an equal or
newer implementation, or the patch is not Pro-relevant.

### `ps5-display.patch` (218 KB) — we already have this, and newer

Our tree already carries the full PS5 display stack:

```text
drivers/ps5/hdmi.c, frl-detect.inc, frl-native.inc, frl-plan.inc,
frl-recovery.inc, frl-native-msgs.h
drivers/gpu/drm/amd/display/amdgpu_dm/ps5-hdmi-fallback.inc
drivers/gpu/drm/amd/display/amdgpu_dm/ps5-hdmi-recovery.{h,inc}
```

with working module parameters:

```text
extended_modes  frl_4k120  frl_yuv420  frl_recovery  allm_avi
frl_rate  frl_rate_max  allm  hdcp_mode  recovery_status  frl_failed
```

plus `ps5_hdmi_select_plan()`, `ps5_hdmi_apply_plan()`, ALLM and USBC DP.

Their patch targets 7.3.5 and depends on `amdgpu_dm_freesync.c`, which our tree
does not have. Replacing our stack with theirs would be a regression, not a fix.
Higher refresh rates are already covered by `extended_modes` and `frl_4k120`.

### `ps5-verde-hdmi.patch` — same reason

Builds on their `ps5-display.patch` and the `drivers/ps5/hdmi.c` we already have
in newer form. HDR/VRR pieces are the only candidates worth revisiting later,
and only after checking what our `hdmi.c` already exposes.

### `ps5-gpu.patch` — we have the governor

Adds `drivers/ps5/gpufreq.c`, a GPU clock governor with a temperature limit.
Our tree already has `drivers/ps5/gpufreq.c`, `mp1.c` and
`amdgpu_fence_ps5_init`. Not replaced.

### `ps5-cpufreq.patch` — not applicable

Requires `drivers/cpufreq/ps5-cpufreq.c`, which our tree does not have, and its
own notes say the rate limit is **off on the Pro**. No benefit for this console.

### `ps5-fan.patch` — needs checking, not blindly applied

Firmware fan control at an 80 °C target. Our tree has `drivers/ps5/fan.c`
already. Not applied because the two implementations differ and a wrong fan
curve is a thermal risk, not a cosmetic one. Worth a separate, careful pass.

### `ps5-s2idle.patch` — not our boot path

Suspend-to-idle support. Our wake path is the loader's S3 chain, not s2idle, and
the patch touches `xhci.c`, `xhci-hub.c` and `amdgpu_drv.c` broadly. High
regression risk for no benefit on this setup.

### `patches/mwifiex/*` — different driver, different console

`ps5-iw620-*` patches. The Pro's Wi-Fi is a MediaTek MT7925 on the in-tree
`mt7925e` driver. IW620 is the **base PS5** chip and is already handled by
`ps5-linux-mwifiex`.

---

## Provenance

Upstream repository: `https://github.com/VivaLaVent/ps5-bazzite-deck`
Patches read at commit `ad6437b` ("pins: beta kernel from v3.0").

Their build targets Linux **7.3.5** plus rmux's `shitshow` patch series. Ours is
**7.2.3** plus our own `linux.patch`. That version gap is why only two of their
patches apply unmodified and the Bluetooth one had to be ported.
