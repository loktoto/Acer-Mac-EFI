# Acer Swift 5 · macOS Sequoia EFI

**A hardware-tested OpenCore profile for the Acer Swift 5 SF514-53T.**

A model-specific configuration template with boot-file checksums, a record of what worked, and a rollback guide. It expects an **existing EFI** for this laptop; it is not a universal or complete EFI bundle.

[Start with the stable guide](stable/SF514-53T-Sequoia-15.8.3/README.md) · [See the hardware checks](stable/SF514-53T-Sequoia-15.8.3/README.md#hardware-verification) · [View the pinned v1 profile](https://github.com/loktoto/Acer-Mac-EFI/tree/sf514-53t-sequoia-15.8.3-efi-v1/stable/SF514-53T-Sequoia-15.8.3)

## Match the profile before copying anything

Use the [stable v1 profile](https://github.com/loktoto/Acer-Mac-EFI/tree/sf514-53t-sequoia-15.8.3-efi-v1) for the reported hardware result, rather than assuming a later source snapshot has been tested. Compare the model, wireless IDs and macOS build below with your own system. If any differ, treat the profile as **unverified** for that machine.

Before installing: check the [boot-file manifest](stable/SF514-53T-Sequoia-15.8.3/SHA256SUMS) against a copy of your known-good EFI and validate the populated configuration separately. A matching manifest verifies the listed files; it does not validate the personalized plist or replace the documented post-boot checks. Do not share a populated plist or device identifiers.

## Tested configuration

| Component | Tested on |
| --- | --- |
| Laptop | Acer Swift 5 SF514-53T · Core i7-8565U · Intel UHD 620 |
| Wi-Fi | Intel Wireless-AC 9560 · PCI `8086:9DF0` · subsystem `8086:0034` |
| macOS | Sequoia 15.8.3 · build `24H241` · Darwin `24.6.0` |
| Bootloader | OpenCore 1.0.9 DEBUG · `ebea824` |

## What worked on the test machine

| Area | Recorded result |
| --- | --- |
| Boot | Internal OpenCore boot passed. |
| Wireless | Native Wi-Fi, AirPods, and bidirectional AirDrop passed. |
| Audio | Speakers and the internal microphone passed. |
| Display and input | Metal acceleration and the Raydium touchscreen driver were active. |

> **Before changing your EFI:** Keep a bootable backup and read the stable guide's Bluetooth recovery and display-off watchdog notes. These checks are evidence for the configuration above, not a compatibility claim for other models or macOS builds.

## Project map

| Resource | Use it for |
| --- | --- |
| [Stable guide](stable/SF514-53T-Sequoia-15.8.3/README.md) | Template, manifest, verification, and rollback |
| [USB experiments](experiments/2026-11-20/README.md) | The Acer microphone fix and Intel 9560 AirDrop development |
| [Diagnostics and research](research/SF514-53T-diagnostics-and-plan.md) | Boot-menu investigation, microphone notes, and the original test plan |
| [EFI validator](scripts/validate-efi.py) | Public template, boot-file manifest, and pinned archive checks |

## License and third-party components

This repository does not currently have a top-level license for the whole collection. The included components retain their own terms: [microphone driver (BSD 3-Clause)](experiments/2026-11-20/intel-sst-mic/LICENSE), [Intel SOF firmware](experiments/2026-11-20/intel-sst-mic/LICENCE.Intel), and the [AirDrop](experiments/2026-11-20/intel9560-airdrop/LICENSE) and [AWDL](experiments/2026-11-20/intel9560-awdl/LICENSE) experiment license texts. The component licenses do not establish one license for the entire EFI.
