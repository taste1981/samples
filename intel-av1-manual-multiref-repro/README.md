# D3D12 AV1 manual reference — in-stream multi-reference failure (Intel Luna Lake)

Reproduces the remaining Intel AV1 manual-reference defect that survives
the "safe shapes" discipline: on Luna Lake (Arc 140V), an AV1
manual-reference stream containing **two-reference frames** fails the
encode, while the identical stream with single references only encodes
cleanly.

**The discipline.** Every reference targets a slot the app explicitly
updated, listed in ascending slot order (the SVC-path convention) — e.g.
`K -> 0 · refs{0} -> 1 · refs{0,1} -> 2`. These are mundane shapes; the
page generates the exact request plans of the d3d12 encode-CI suite
(same seeded generator), so any suite bisect result maps 1:1 to a preset.

**The defect.** On Luna Lake the 3-slot and 7-slot plans die with an
encode error while the 2-slot (single-reference) plan passes; the failing
session can wedge the GPU encoder process for the rest of the Chrome
launch. The exact driver error line is not yet characterized — capture
`chrome_debug.log` and include the `D3D12VEA error` line in the bug
report.

**Run:**

```
chrome.exe --enable-experimental-web-platform-features \
  https://taste1981.github.io/samples/intel-av1-manual-multiref-repro/intel_av1_manual_multiref_repro.html
```

Add `--enable-logging --v=1` to capture the driver error line.

Presets: minimal 3-frame (the first two-reference shape), the l1t3-emu
phase (12 frames), l1t1+l1t2+l1t3 (23 frames), and the full 240-frame
3-slot / 7-slot plans (known failing). Short presets run a
single-reference A/B control over the same frames; the page decodes back
in-page and scores each frame. (The l1t2-emu T0 frames use
`refs{0} -> 0` — the intentional T0 self-reference of the SVC pattern.)

Expected: Intel Luna Lake (Arc 140V). Other vendors report "not
reproduced" (NVIDIA encodes the same plans cleanly since the
explicit-update discipline was applied).
