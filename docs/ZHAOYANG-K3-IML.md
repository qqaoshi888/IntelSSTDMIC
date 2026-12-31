# Lenovo ZhaoYang K3-IML (Comet Lake, 2 DMIC on PDM1)

Layout 8. Verified on one machine, see "Verification" below.

| Item | Value |
| --- | --- |
| Machine | Lenovo ZhaoYang K3-IML (`81M4`), i5-10210U |
| Audio controller | Intel Comet Lake PCH-LP cAVS 1.8, PCI `8086:02c8`, subsystem `17aa:3816` |
| Codec | Realtek ALC257 |
| Microphones | 2 PDM DMIC (ACPI NHLT: 2 mics, array type 0x0a), wired to **PDM1** |
| macOS | 15.8.5 (OpenCore) |

## What differs from layout 5 (XiaoXin Pro 13 2020)

The 2 mic array on this board is connected to the second PDM controller (`PDM1`), not the
default `PDM0`. This is a known Lenovo Comet Lake quirk, reported for this exact model in
[thesofproject/linux#4099](https://github.com/thesofproject/linux/issues/4099): the DSP
captures pure digital silence from `PDM0` even though boot, IPC setup, DMA and the
AppleHDA injection hook all succeed.

`IpcReplay2ch.hpp` was captured from a XiaoXin Pro 13 and names PDM controller 0 in its
`DAI_CONFIG` message: `pdm[0].id` sits in the low 16 bits of word 31
(`sof_ipc_dai_config` + `sof_ipc_dai_dmic_params`, 8-byte header included).

Changes:

1. `LayoutConfig::pdmCtrlId` (from `dsp.pdmCtrlId`, default 0) selects the PDM controller.
2. `IpcCommon.hpp` marks `DAI_CONFIG` messages with `kPatchDaiConfig`; `replay()` replaces
   only `pdm[0].id` with the layout's value before sending. Enable bits and everything else
   stay as captured.
3. Layout 8 is layout 5's 2 ch pipeline with `pdmCtrlId = 1` and subsystem `17aa:3816`, so
   auto-selection (with `-sstdmiclayout=auto` or with no boot argument at all) picks it on
   this machine.

## Verification

The same one-field change (`0x00010000` -> `0x00010001` in the 2 ch `DAI_CONFIG`) was first
tested on TGLDmic 0.6.5 on this machine: the internal microphone went from digital silence
to normal voice levels in Voice Memos (DSP boot/IPC/hook state unchanged). Voice Memos
waveform of the 7.2 s test recording: peak ~4980, RMS 360-800, versus peak 6 / RMS ~5 of the
pure digital silence recorded before the change.

IntelSSTDMIC 1.0.9 with the same one-word change applied to the 2 ch `DAI_CONFIG` in the
release binary (`0x00010000` -> `0x00010001` at file offset `0x135bc`), macOS 15.8.5 /
OpenCore, `-sstdmiclayout=auto`:

- `ioreg -r -c IntelSSTDMIC -l`: `DspAlive = Yes`, `BootResult = OK FW_READY`,
  `HookFillFail = 0`, `HookFills` growing; the binary patch only changes the PDM controller
  id in the sent message, so the layout id reported is still 5.
- Internal microphone captures live audio (confirmed on the input level meter in
  系统设置 → 声音 → 输入).

The source change of this PR (layout 8, `pdmCtrlId = 1`) was not compiled locally: the
machine has no Xcode command line tools. It produces the same `DAI_CONFIG` message with
`pdm[0].id = 1` that was verified above.

Not checked: 4 ch layouts on PDM1 (they still use PDM0 + PDM1 as captured), other Lenovo
Comet Lake models with 2 mics on PDM1. If another board has its array on PDM1, adding
`pdmCtrlId = 1` to its layout should be enough; a new layout id is needed because the
existing layout's subsystem id (or the platform default) cannot carry the PDM setting.
