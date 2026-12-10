# D3D12 H.264 L1T3 — last-T2 misprediction reproduction

Reproduces an Intel media-driver defect in the D3D12 H.264 encoder with
3 temporal layers (L1T3): the **last T2 of each 4-frame group is predicted
from the wrong reference picture**, while the bitstream itself is conformant
(the slice header signals the correct long-term reference, the T1).

## Temporal structure

The L1T3 pattern is `T0, T2, T1, T2`:

| frame in group | layer | must be predicted from |
|---|---|---|
| 0 | T0 | previous T0 |
| 1 | T2 | T0 |
| 2 | T1 | T0 |
| 3 | T2 (the last T2) | **T1** |

On the affected drivers, the last T2 is predicted from the wrong picture
even though the signaled reference is correct. Two observable signatures:

1. Under motion, the quality of every position-3 frame collapses (a visible
   pulse every 4th frame at 30 fps).
2. Decoded position-3 frames match the **next** captured input better than
   their own input.

Related driver issue: the Intel D3D12 driver does not support marking a
frame as *not used for reference* in H.264 encoding, so Chromium keeps
**every** frame reference-marked — and the defect occurs in exactly that
configuration (it does **not** reproduce when non-reference frames are
used, nor on other vendors with the same Chromium configuration). It is
**not a regression**: the behavior is present on all Intel platforms that
support H.264 D3D12 encoding, regardless of the driver version.

## Run

1. The page is published at
   <https://taste1981.github.io/samples/d3d12-l1t3-repro/h264_l1t3_repro.html> —
   no download needed. Open it in Chrome (any recent build; Canary or
   Chromium) on a machine with an Intel GPU that supports the D3D12 video
   encoder:

   ```
   chrome.exe --enable-features=D3D12VideoEncodeAcceleratorL1T3 https://taste1981.github.io/samples/d3d12-l1t3-repro/h264_l1t3_repro.html
   ```

   **Close all existing Chrome windows first** — including the background
   process in the notification-area tray — otherwise the flag is silently
   ignored and the page prints "no supported L1T3 H.264 config".

2. The run uses the device camera: allow the permission prompt, click
   **Start**, and **wave your hands quickly in front of the camera for the
   whole ~10-second run** — motion is required to expose the defect. If the
   device has no camera, add `--use-fake-device-for-media-stream` (a
   deterministic moving pattern is used instead).

## Expected results

- **Affected driver** (e.g. Intel Arc 140V): the page prints
  `BUG REPRODUCED: ... position-3 frames decode closer to the NEXT input
  than their own; position 3 is N dB below position 0`, with `N` in the
  4–20 dB range depending on the scene motion. The last-T2 rows of the
  table are clearly worse than the others.
- **Healthy encoder** (e.g. NVIDIA with the same Chromium build): all four
  positions score nearly identically, and the page prints
  `Not reproduced on this configuration`.

The page also verifies the configuration assumptions: the encoder is H.264
High with `scalabilityMode: L1T3` and Annex B output, and the Intel
non-reference-frames workaround is active (all position-3 frames are
reference-marked). The encoded stream can be downloaded for offline
analysis (ffmpeg decodes it cleanly — the stream is conformant).

## Why the stream is conformant but the video is wrong

The slice headers are written from the application's picture parameters and
signal the correct reference (`long_term_pic_num` of the T1). The driver's
internal prediction for the last T2, however, uses a different picture. With
moving content, the coded residual therefore reconstructs a frame that
resembles the next input when decoded — which the page detects as
`PSNR vs next source` exceeding `PSNR vs own source`.
