# D3D12 AV1 manual reference — post-keyframe wrong-prediction repro (Intel)

Reproduces an Intel driver defect in the D3D12 AV1 encoder's manual
reference buffer control path (WebCodecs `scalabilityMode: 'manual'` +
`referenceBuffers`/`updateBuffer`).

**The defect.** A keyframe refreshes every DPB slot
(`refresh_frame_flags = 0xFF`), so immediately after it any slot holds the
keyframe picture and is a valid, perfect reference. On affected Intel
drivers, an inter frame that references a slot *other than the keyframe's
update slot* is encoded from the wrong picture (the decoded frame is
garbage — ~14 dB against its source) and the driver writes broken output
metadata (`WrittenSubregionsCount = 0`), which Chromium reports as:

```
D3D12VEA error 13: D3D12VideoEncodeAV1Delegate: unexpected number of
subregions: 0, expected 1.
```

Longer random reference patterns escalate into hard encode failures and a
wedged GPU encoder process.

**Run:**

```
chrome.exe --enable-experimental-web-platform-features \
  https://taste1981.github.io/samples/intel-av1-manual-keyframe-repro/intel_av1_manual_keyframe_repro.html
```

Add `--enable-logging --v=1` and grep `chrome_debug.log` for the
`unexpected number of subregions` line.

Presets: minimal 2-frame plans (4-slot and 7-slot variants — silent
wrong prediction) and an 8-frame random plan (hard failure). The page
decodes the stream in-page and scores each frame against its source.

Expected: Arc / Core Ultra (seen on Arc 140V, Chrome 161). Other vendors
report "not reproduced".
