# NV AV1 manual-ref crash — RTX 5090

Encodes `K -> 0 · refs{0} -> 6 · refs{6} -> 0` with the manual reference
buffer API. On an NVIDIA RTX 5090 the third frame fails the encode: a
reference to the slot the immediately previous frame updated, right after
the keyframe. (Distinct from `nv-manual-ltr-repro`, where the referenced
slot was never updated.)

**Run:**

```
chrome.exe --enable-experimental-web-platform-features https://taste1981.github.io/samples/nv-av1-manual-updated-slot-repro/
```

The page auto-runs the 3-frame trigger; other presets cover the update-slot /
reference-slot variants, the 5-consecutive-updates shape, the exact 22 suite
frames, the full 240-frame seeded random phase, and a single-ref control.
On load it first verifies AV1 hardware encode support (`isConfigSupported`)
and probes `getAllFrameBuffers()` until the real slot count settles, then
runs the trigger.

**Capturing the D3D12 debug layer:**

1. Chromium does not enable the debug layer itself. Force it on with the
   DirectX Control Panel (`dxcpl.exe`): Direct3D 12 → Debug Layer → Force On
   for the chrome.exe executable.
2. The layer's messages go to `OutputDebugString` — capture with Sysinternals
   DebugView or under a debugger.
3. Chromium-side driver error line: `--enable-logging --v=1` → `chrome_debug.log`.
4. The post-failure init wedge suggests device removal — DRED can be enabled
   in dxcpl the same way.

A failed run wedges the GPU encoder process for the rest of the Chrome
launch — restart Chrome between attempts.
