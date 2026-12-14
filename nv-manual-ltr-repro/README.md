# D3D12 manual reference — long-term-reference bookkeeping repro (NVIDIA)

Reproduces an NVIDIA driver defect in the D3D12 encoder's manual reference
buffer control path (WebCodecs `scalabilityMode: 'manual'` +
`referenceBuffers`/`updateBuffer`).

**The defect.** A keyframe refreshes every DPB slot
(`refresh_frame_flags = 0xFF`), so immediately after it any slot holds the
keyframe picture and is a valid, perfect reference. On affected NVIDIA
drivers the keyframe is only registered in its update slot of the
driver's long-term-reference bookkeeping: referencing any other slot
fails the encode with

```
D3D12VEA error 22: Long term reference frame index N is not found
```

(Chromium's WebCodecs surfaces it as `EncodingError: Encoding error.` /
`Flushing error.` at the frame or at flush.) The same bookkeeping
divergence, when it does not fail outright, is also the root cause of
non-conformant manual-reference streams (decoders report "Could not find
ref with POC" / "reference count overflow").

**Run:**

```
chrome.exe --enable-experimental-web-platform-features \
  https://taste1981.github.io/samples/nv-manual-ltr-repro/nv_manual_ltr_repro.html
```

Add `--enable-logging --v=1` and grep `chrome_debug.log` for the
`Long term reference frame index` line.

Presets: minimal 2-frame plans (3-slot and 4-slot variants) and an
8-frame random plan. The page decodes any successfully encoded frames
in-page and scores them against their source.

Expected: NVIDIA (seen on GTX 1660 Ti / TU116, Chrome 161, H.264).
Other vendors report "not reproduced".
