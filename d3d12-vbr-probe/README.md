# D3D12 VEA hardware VBR probe

Single-file WebCodecs page that compares **VBR vs CBR** encode→decode of the
WebGPU pixel-test pattern (four-color 200×200 canvas, 10 Mbps) across H.264,
HEVC and AV1, with the reference pattern shown side by side.

The page mirrors the WebGPU pixel test's encoding configuration
(`content/test/data/gpu/webcodecs/webcodecs_common.js`): plain
`{codec, width, height, bitrate, framerate}` encoder config + annexb, every
frame encoded with `{keyFrame: false}`, and the decoder configured from the
encoder's `decoderConfig` metadata.

Live page:
<https://taste1981.github.io/samples/d3d12-vbr-probe/vbr_probe.html>

## Why it exists

Chromium's D3D12 video encoder (the `[D3D12 VEA] Use hardware VBR for
variable bitrate requests` change) routes variable-bitrate requests to the
driver's hardware VBR when the driver advertises it, instead of the software
rate controller (CQP). On NVIDIA GPUs the driver's H.264 VBR mis-predicts
one edge macroblock of the **first frame**: the left-edge MB that holds the
yellow/blue boundary comes out washed out (e.g. `RGB(69,69,195)` instead of
`(0,0,255)`), while every following frame is fine and CBR is unaffected.

* H.264 VBR — washed-out edge MB on NVIDIA (edge-MB MAE ≈ 106 vs ≈ 25 for CBR)
* HEVC VBR — no such artifact (edge-MB MAE ≈ 18 vs ≈ 28 for CBR)
* AV1 — runs wherever AV1 HW encode/decode exist (e.g. Intel Arc, AMD RDNA3)

Chromium workaround: GPU driver bug list entry `disable_d3d12_h264_vbr`
(entry 520, NVIDIA, crbug 598657131) keeps VBR on the software rate
controller on NVIDIA.

## Running

Use a Chromium build that contains the hardware-VBR change (Canary once it
ships; otherwise a build of the CL), launched with:

```
chrome.exe --no-sandbox \
  --disable-features=MediaFoundationVideoEncodeAccelerator \
  "path/to/vbr_probe.html?codec=h264"
```

`?codec=` = `h264` (default) | `hevc` | `av1`; `?mode=` = `variable` |
`constant` | `both` (default); `?bitrate=` (default 10000000),
`?fps=` (24), `?size=WxH` (200x200) and `?codecstr=` override the defaults.
The encoder requests `prefer-hardware`, so a missing hardware VEA fails
loudly (`CONFIG NOT SUPPORTED`) instead of silently falling back to
software. Check the backend at `chrome://media-internals`.

The page also exposes the encoded chunks (`window._chunks`); a CDP script
can concatenate them for external analysis (e.g. `ffmpeg -debug qp`,
stream analyzers).
