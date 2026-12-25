# D3D12 HEVC manual reference — post-keyframe suspected-wrong-prediction repro (Intel)

Reproduces an Intel driver defect in the D3D12 HEVC encoder's manual
reference buffer control path (WebCodecs `scalabilityMode: 'manual'` +
`referenceBuffers`/`updateBuffer`).

**The defect.** On Arrow Lake (Arc 140T iGPU), every inter frame after the
first keyframe is suspected to be encoded from the wrong picture: the decoded
output matches a zero-motion copy of the *last keyframe*, regardless of the
requested reference list (12–18 dB against the source, keyframes themselves
~31 dB). The first P frame after the *first* keyframe is healthy — the
second keyframe breaks the mapping, and every later P frame silently
mispredicts. No D3D12VEA error lines are emitted (silent suspected wrong
prediction).

Chromium signals the full DPB in the picture's reference descriptors across
keyframes; the driver-side suspect is the DDI recycle-table reset on IDR
frames (`FindFirstUnusedFrameIdx` wipes the FrameIdx→resource map), after
which the still-signaled DPB textures no longer resolve. The AVC DDI fixed
the same disease class in PR 274801 (VSMGWL-86475); the HEVC DDI still
needs the equivalent fix.

**Run:**

```
chrome.exe --enable-experimental-web-platform-features --no-sandbox \
  https://taste1981.github.io/samples/intel-hevc-manual-keyframe-repro/intel_hevc_manual_keyframe_repro.html
```

`--no-sandbox` lets the GPU process load unsigned/in-development driver
builds. Add `--enable-logging --log-file=%TEMP%\chrome_d3d12_enc.log
--vmodule=*d3d12*=2` and attach the log with the report (any `D3D12VEA
error` lines are relevant; the defect is expected to be silent).

Presets: minimal trigger (K→0, P refs{0}→1, K→0, P refs{0}→1 — the first P
healthy, the second P ~17 dB), minimal×3, a slot-0 self-reference control
(same 4-frame shape with every P updating slot 0 — isolates the second DPB
slot as the trigger), the CI suite's l1t2-emu phase (the 17.7 → 14.5 → 12.3
dB decay), a single-keyframe chain control (isolates the second keyframe as
the trigger) and a no-manual-refs control (isolates the manual reference
path). Notation: `refs{a,b}` = predict from DPB slot(s) a,b; `->n` = write
the new picture into DPB slot n. The page decodes the stream in-page and
scores each frame against its regenerated source (the CI suite's 5-px/frame
bar pattern, so numbers compare directly).

Expected: Arrow Lake (seen on Arc 140T, Chrome 162). Other vendors report
"not reproduced" — NVIDIA (TU116, RTX 5090) encodes the same plans
correctly.
