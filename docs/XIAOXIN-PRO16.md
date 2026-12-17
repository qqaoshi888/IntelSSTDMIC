# Lenovo XiaoXin Pro 16 IRH8 (Alder Lake, 2 DMIC)

Layout 7. See "Verification" below for the status of the on-machine checks.

| Item | Value |
| --- | --- |
| Machine | Lenovo XiaoXin Pro 16 IRH8 |
| Audio controller | Intel Alder Lake / Raptor Lake cAVS 2.5, PCI `8086:51ca`, subsystem `17aa:3846` |
| Codec | Realtek ALC257 |
| Microphones | 2 PDM DMIC on the DSP |
| macOS | _(fill in the version you tested)_ |

## What this machine needs

1. **Matching PCI id.** The HDA controller is `8086:51ca` (Raptor Lake PCH-P, mapped to the
   Alder Lake cAVS 2.5 engine and `sof-adl.ri`). The upstream Raptor Lake id mapping
   (`0x51ca`/`0x51cb`/`0x51ce`/`0x51cf`) is required for the driver to attach at all.

2. **Layout auto-selection from the subsystem id.** Layout 7 lists `subsystems: ["17aa:3846"]`,
   so when `-sstdmiclayout` is absent the driver picks this layout from the machine's own PCI
   subsystem id and does not depend on a boot argument making it into the kernel argument block.
   `-sstdmiclayout=7` forces it explicitly.

3. **Layout values.** Alder Lake engine, 2 DMIC, `sourceChannels` 2 (one PDM controller), HDA
   stream 6 / PCM tag 7 / pipeline 57, 57 safety frames, `gain` 100, 44.1/48 kHz and
   16/24/32-bit. The firmware image is the embedded `sof-adl.ri`.

## Internal-mic negative-cache fix

This machine also exposed a timing bug in `hasImicEngine()`. That function used to cache a
"no IMic engine present" result the first time it ran — which is during `initHardware`, before
AppleHDA has finished registering its `DevShortNameIMic` engine in the IORegistry. The cached
`false` then persisted, so the driver could misclassify a `DevShortNameIn` engine and never take
over the internal microphone.

The fix defers the negative result: an absent IMic is only cached once the input engine has
actually started (`DspDeviceEvent::Start`, or a running native engine seen in `tryFillInput`).
A positive detection is still cached permanently. This is a general correction — machines that
do have a dedicated IMic engine, and the line-in path, behave exactly as before.

## Install

`EFI/OC/Kexts/IntelSSTDMIC.kext` after Lilu. No boot argument is required:

```
(no -sstdmiclayout needed; layout 7 is selected from subsystem 17aa:3846)
```

`-sstdmiclayout=7` still forces it, and `-sstdmiclayout=0` keeps native HDA.

## Verification

Checked in ioreg (`ioreg -r -c IntelSSTDMIC -l`), macOS 14.6 (Darwin 23.6):

- `LayoutId = 7`, `LayoutAutoMatched = Yes` (subsystem `17aa:3846`, no boot argument needed)
- `PlatformFamily = AlderLake`, `EngineClass = AdlDspAudioEngine`, `DspActive = Yes`,
  `DspAlive = Yes`, `Ready = Yes`, `LastError = OK FW_READY`
- `HookRouteOk = 1`, `HookRouteEngine = 31` (all five lifecycle hooks installed without
  recording first)
- `ImicStreams = 1`, `ImicTag = 1`; the log shows
  `internal mic engine AppleHDAEngineInput:1F,3,0,1,0:1 -> tag 1, safety 57, 1 stream(s)`
- `HookFills = 2901`, `HookFillOk = 2901`, `HookFillFail = 0`, `FillFailMask = 0`,
  `HookFrames = 1455104` — one fill per hook call while active, no failed fills.
- `Streaming`/`SetupDone` read `No` when ioreg is sampled between recordings: `active` is only
  true while the engine is running. The log shows two complete `streaming into descriptor 0
  (tag 1), 8 B/frame, 24576 frames` / `stream stopped (engine stop)` cycles, so start/stop
  works.

The second HDA input engine (`DevShortNameLini`, line-in) is deliberately left unclaimed — it
takes the native AppleHDA path, as designed. This machine names its built-in mic engine
`DevShortNameIMic` directly, so it is matched on the first check; the deferred-negative-cache
fix is inert here but harmless.

Sleep/wake was checked: the internal microphone works after wake.

Not checked: other XiaoXin / Raptor Lake machines, 4-channel capture on this layout, or numeric
levels (noise floor / SNR / clipping).
