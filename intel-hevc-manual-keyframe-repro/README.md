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

**Second defect — 3-slot GPU crash** (`crashrepro` / `crashfull` presets).
With the 3-slot manual buffer cap, the suite's 3-slot hevc-manual-stress
stream crashed the Arc 140T GPU encoder at stream frame 823: `Encoding
error.` (D3D12VEA error 32), then the encoder wedged — `0x887A0006
DXGI_ERROR_DEVICE_HUNG` on later operations and `D3D12CreateDevice` failed
until reboot; every further encode attempt returned `Encoder initialization
error.` Deterministic at 720p and 1080p, always at the same frame. The
failing pattern (the crash frame back to the nearest keyframe, replaying the
suite plan byte-exact):

```
K -> 0          P refs{0} -> 2    P refs{2} -> 0    P refs{2} -> 0
P refs{0} -> 2  P refs{2} -> 1    P refs{1,2} -> 0
P refs{0,1,0} -> 2                <- aliased TRIPLE reference (slot 0 twice)
P refs{2} -> 1                    <- the driver dies on this frame
```

The aliased triple is the first reference list of the whole 1000-frame run
with three entries where one slot repeats; the frame itself still encodes,
and the fault surfaces on the NEXT submission (deferred device-lost). The
suspect is the Intel DDI's consolidated FrameIdx indirection collapsing on
the duplicated list entry and corrupting the recycle table used to resolve
the next frame's references. `crashrepro` runs the 9-frame window above;
`crashfull` runs the full 824-frame prefix (0..823) in case the wedge needs
the long-run DPB history. Both require a build with the 3-slot cap and
report `ENCODER ERROR at frame N — matches the ARL 3-slot crash signature`
if the driver dies; on a healthy driver they complete with a "Crash NOT
reproduced" banner. Run `crashrepro` first.

Expected: Arrow Lake (seen on Arc 140T, Chrome 162). Other vendors report
"not reproduced" — NVIDIA (TU116, RTX 5090) encodes the same plans
correctly (the crash presets complete without an encoder error).
