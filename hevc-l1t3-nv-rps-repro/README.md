# D3D12 HEVC L1T3 — dropped T0 reference reproduction (NVIDIA)

Reproduces an NVIDIA driver defect in the D3D12 HEVC L1T3 encoder: the
driver writes only the currently-used references into the HEVC slice RPS
(`st_ref_pic_set`) and drops the kept T0 reference that Chromium signals
as unused-for-this-frame but kept-for-future-frames
(`IsRefUsedByCurrentPic = FALSE` — spec-conformant). The decoder evicts
T0, and every later T0 frame is predicted from an evicted picture:
decoded quality steps down at every T0 (position 0 of each 4-frame
group), drifting to ~11 dB over 300 frames (T0-only subset: ~32 dB).
Strict decoders (ffmpeg) fail outright ("Could not find ref with POC").
HEVC L1T2 and H.264 L1T3 are unaffected; Intel Arc 140V is correct.

**Run (both flags required on NVIDIA):**

```
chrome.exe --enable-features=D3D12VideoEncodeAcceleratorL1T3 \
  --disable-gpu-driver-bug-workarounds \
  https://taste1981.github.io/samples/hevc-l1t3-nv-rps-repro/hevc_l1t3_nv_rps_repro.html
```

- `--enable-features=D3D12VideoEncodeAcceleratorL1T3` enables HEVC L1T3
  support (off by default).
- `--disable-gpu-driver-bug-workarounds` disables the Chromium workaround
  `disable_d3d12_hevc_l1t3_encoding` (GPU workaround entry 518) that hides
  this defect.

The page detects each missing flag and reports it. It encodes a synthetic
moving pattern with scalabilityMode 'L1T3' ([T0, T2, T1, T2]), decodes the
stream in-page, and scores every frame against its source, grouped by its
position in the 4-frame group.

Expected: NVIDIA (seen on GTX 1660 Ti / TU116, driver 576.88; reported on
RTX; likely fixed in newer drivers). Healthy encoders (Intel) report "not
reproduced" and serve as the A/B.
