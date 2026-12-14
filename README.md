# Hackintosh audio · Five HDA options compared

**14 December 2026** · Intel HD Audio on macOS, with a focus on Tahoe 26

[Downloads and creators](#downloads-and-creators) · [Credits](#credits) · [Timeline](HISTORY.md) · [Verified packages](PACKAGES.md) · [Hackintool request #263](https://github.com/benbaker76/Hackintool/issues/263)

## Which one fits your setup?

**For a Tahoe test that stays in the EFI**, IOAudioHDA offers the fewest external audio dependencies. **For a known working AppleALC layout**, SimpleHDA’s native mode preserves that investment. **For an installer-based workflow**, HDAUniversal offers a guided installation with a more involved rollback.

| Project | Main advantage | Main drawback |
| --- | --- | --- |
| **AppleHDA** | On older macOS releases that include it, Apple supplies the driver with the OS. A working configuration can stay in place. | Missing from stock Tahoe. Adding AppleALC alone cannot bring it back. |
| **VoodooHDA** | Long project history. A generic alternative when no AppleALC layout fits. | Different packages use different installation methods. A successful test of one build tells you little about another. Check each jack and microphone. |
| **SimpleHDA** | Native mode reuses a known layout. Version 1.0.3 also includes a generic fallback. | Requires Lilu and specific OpenCore settings. A separate active AppleALC can override the intended generic mode. |
| **HDAUniversal** | Daniel Maldonado’s **PKG** guides installation and supports familiar layout IDs without separate AppleALC. | Installs into macOS. Switching EFI folders alone leaves the driver installed. Removing it requires a separate cleanup step and reboot. |
| **IOAudioHDA** | One bootloader-injected kext. Automatic path detection and no layout ID to select. | First released on 13 December 2026. Limited published hardware coverage so far. Check your actual ports, especially combo jacks and wake behavior. |

### What changes on disk?

| Option | Delivery and location | How to return to the previous setup |
| --- | --- | --- |
| AppleHDA | Supplied by supported macOS versions | Preserve the OS driver. Revert any separate EFI patches you introduced. |
| VoodooHDA | [Classic kext ZIP](https://github.com/CloverHackyColor/VoodooHDA/releases/tag/Release368), [Tahoe package](https://github.com/chris1111/VoodooHDA-Tahoe) or [separate injector](https://github.com/chris1111/VoodooHDA-Bootloader-Injector) | Use the removal method for the build you installed. Check for an installed preference pane. |
| SimpleHDA | OpenCore EFI for the kext. The optional HAL package is a separate macOS installation. | Restore the previous EFI. If you installed the optional HAL component, account for it separately. |
| HDAUniversal | Olarila ZIP → **HDAUniversal.pkg** → `/Library/Extensions/HDAUniversal.kext` | Follow [MaLd0n’s cleanup instructions](https://olarila.com/topic/46593-hdauniversal-applehda-like-audio-kext-for-macos-tahoe-and-hackintosh-systems/) and reboot before trying another driver. |
| IOAudioHDA | OpenCore or Clover EFI | Restore the previous EFI and its audio settings. Check for drivers left by earlier installers. |

**Why the PKG matters.** A ZIP describes how a download is packaged. It says nothing about where the driver runs. Olarila’s ZIP contains an installer, while Chris’s IOAudioHDA ZIP contains a kext for the bootloader. If you want to test on a spare USB EFI without changing the installed OS, the official HDAUniversal package does not meet that requirement.

**What we cannot rank from documentation.** Sound quality, noise, microphone gain and sleep recovery depend on the machine. No controlled listening test was performed. [Use the same checks for each driver](PACKAGES.md#hardware-test-sheet).

## Dependencies at a glance

“AppleALC” means a **separate AppleALC.kext**. “AppleHDA” indicates whether the audio path uses Apple's driver. Lilu requirements refer to audio alone. Other parts of your EFI may still need Lilu.

| Audio path | AppleHDA | AppleALC | Lilu |
| --- | --- | --- | --- |
| AppleHDA · Apple | The driver itself | No¹ | No¹ |
| VoodooHDA 3.6.8 | No | No | No |
| SimpleHDA 1.0.3 · native | Restored | Optional² | ≥ 1.7.1 |
| SimpleHDA 1.0.3 · generic | No | No | ≥ 1.7.1 |
| HDAUniversal · Olarila package | No | No | No |
| IOAudioHDA 1.0.1 | No | No | No |

¹ AppleHDA ships with earlier macOS versions. On a Hackintosh, [AppleALC](https://github.com/acidanthera/AppleALC) commonly adapts AppleHDA to a specific codec and layout. That patching route requires [Lilu](https://github.com/acidanthera/Lilu). Tahoe removed AppleHDA, so AppleALC alone cannot restore the missing driver. See [the Tahoe explanation](https://github.com/chris1111/IOAudioHDA#readme).

² **Check your version.** [SimpleHDA 1.0.2](https://github.com/laobamac/SimpleHDA/blob/v1.0.2/README.en.md) required external AppleALC. In 1.0.3, a running external AppleALC takes priority over the embedded provider. The generic mode uses an embedded VoodooHDA backend and needs no layout. The author documents `-shdavd` for this mode.

## Downloads and creators

### 1 · AppleHDA — Apple

Part of the operating system on supported older releases. No official standalone GitHub download was identified. [Apple macOS downloads](https://support.apple.com/en-us/102662) · [AppleALC releases by Acidanthera](https://github.com/acidanthera/AppleALC/releases) · [Lilu releases](https://github.com/acidanthera/Lilu/releases)

### 2 · VoodooHDA — the VoodooHDA contributors

Independent HDA driver. [SourceForge](https://sourceforge.net/projects/voodoohda/) credits autumnrain, slice2009 and zenith432. [CloverHackyColor](https://github.com/CloverHackyColor/VoodooHDA) maintains the GitHub project. Check the build instructions for your macOS version. The classic package and bootloader variants differ.

[3.6.8 release](https://github.com/CloverHackyColor/VoodooHDA/releases/tag/Release368) · [All releases](https://github.com/CloverHackyColor/VoodooHDA/releases) · [Tahoe project by chris1111](https://github.com/chris1111/VoodooHDA-Tahoe)

### 3 · SimpleHDA — laobamac

OpenCore and Lilu provide two audio paths in 1.0.3. Native mode suits a known working layout. Generic mode uses the bundled VoodooHDA backend. Credit also goes to the AppleALC, Lilu, VoodooHDA and MacKernelSDK contributors.

[1.0.3 release](https://github.com/laobamac/SimpleHDA/releases/tag/v1.0.3) · [All releases](https://github.com/laobamac/SimpleHDA/releases) · [Version-specific requirements](https://github.com/laobamac/SimpleHDA/blob/v1.0.3/README.en.md)

### 4 · HDAUniversal — Daniel Maldonado / MaLd0n, Olarila

An independent driver that understands AppleALC-style layout IDs. Using `alcid` does not mean AppleALC must be installed. The author distributes an installer for `/Library/Extensions`. The archive labelled **1.0.1** contains a kext reporting **1.0.46**. [Package details](PACKAGES.md)

[Official downloads](https://olarila.com/files/macOS-Applications/HDA-Universal/) · [Olarila file browser](https://olarila.com/files/?dir=macOS-Applications/HDA-Universal) · [Author’s announcement and instructions](https://olarila.com/topic/46593-hdauniversal-applehda-like-audio-kext-for-macos-tahoe-and-hackintosh-systems/)

[HDAUniversal Bootloader Injector by chris1111](https://github.com/chris1111/HDAUniversal-Bootloader-Injector) is a separate project with build-specific limits. Follow its own compatibility notes.

### 5 · IOAudioHDA — chris1111

A standalone OpenCore or Clover driver for x86_64. It discovers codec paths without `alcid` or `layout-id`. It embeds code from Apple's [IOAudioFamily](https://github.com/apple-oss-distributions/IOAudioFamily), a different component from AppleHDA. Chris also credits the Linux HD-audio work, Acidanthera and the CloverHackyColor team.

The author lists macOS 11–27 and reports specific Tahoe tests including IDT 92HD91BXX, Realtek ALC221 and Conexant CX8200. These examples do not establish support for every codec or output.

[1.0.1 release](https://github.com/chris1111/IOAudioHDA/releases/tag/v1.0.1) · [All releases](https://github.com/chris1111/IOAudioHDA/releases) · [Hardware tests](https://github.com/chris1111/IOAudioHDA#tested-hardware) · [InsanelyMac announcement](https://www.insanelymac.com/forum/topic/363529-ioaudiohda-native-hd-audio-from-the-bootloader/)

## Reading the Sound table in Hackintool

The **codec** identifies the audio chip. The **Kext** column shows the bundle identifier reported by the audio device. For example, a Realtek ALC887 can report `com.apple.driver.AppleHDA` both on an older macOS installation and after SimpleHDA restores AppleHDA on Tahoe.

A useful way to distinguish those cases would be to keep the reported identifier and show the audio solution alongside it. For SimpleHDA, check the effective `SimpleHDABackend` and `SimpleHDAALCProvider` properties for the same controller. If the evidence is inconclusive, leave the solution unknown. A kext listed in the EFI alone cannot identify which driver handles that codec.

[Hackintool audio detection](https://github.com/benbaker76/Hackintool/blob/master/Hackintool/Sources/Features/Sound/AudioDevice.swift) · [SimpleHDA diagnostics](https://github.com/laobamac/SimpleHDA/blob/v1.0.3/README.en.md) · [Display proposal #261](https://github.com/benbaker76/Hackintool/issues/261)

## Before switching

Use one driver for a given audio controller. Keep a working EFI backup. Check the exact release documentation before changing any dependencies. Test playback, headphones, microphone, volume control and sleep/wake individually. HDMI and DisplayPort audio may use a different controller.

**Hackintool** · [IOAudioHDA was suggested to Ben Baker in issue #263](https://github.com/benbaker76/Hackintool/issues/263). Inclusion was pending at publication.

## Credits

### Drivers and their creators

- **Apple** developed AppleHDA and the [IOAudioFamily framework](https://github.com/apple-oss-distributions/IOAudioFamily). They serve different roles in macOS audio.
- **VoodooHDA** — [autumnrain, slice2009 and zenith432](https://sourceforge.net/projects/voodoohda/) are credited on SourceForge. Thanks to [CloverHackyColor and its contributors](https://github.com/CloverHackyColor/VoodooHDA) for continued development and to [chris1111](https://github.com/chris1111/VoodooHDA-Tahoe) for the Tahoe installer.
- **[laobamac](https://github.com/laobamac/SimpleHDA)** developed SimpleHDA, combining AppleHDA restoration with an alternative generic audio path. See the [third-party acknowledgements](https://github.com/laobamac/SimpleHDA/blob/main/NOTICE.md).
- **[Daniel Maldonado (MaLd0n) and Olarila](https://olarila.com/topic/46593-hdauniversal-applehda-like-audio-kext-for-macos-tahoe-and-hackintosh-systems/)** — Daniel developed HDAUniversal. Olarila provides testing, documentation, distribution and community support.
- **[chris1111](https://github.com/chris1111/IOAudioHDA)** created IOAudioHDA. His [technical credits](https://github.com/chris1111/IOAudioHDA#credits-and-sources) acknowledge Apple, Intel, the Linux HD-audio developers, Acidanthera and the VoodooHDA bootloader work.

### Audio patches, tools and testing

- **[vit9696](https://github.com/vit9696) and [Acidanthera](https://github.com/acidanthera)** — AppleALC, [Lilu](https://github.com/acidanthera/Lilu) and [MacKernelSDK](https://github.com/acidanthera/MacKernelSDK). [AppleALC’s credits](https://github.com/acidanthera/AppleALC#credits) recognize **toleda**, **Mirone**, **Pike R. Alpha** and other contributors for layouts, patches and codec research.
- **[Ben Baker (headkaze)](https://github.com/benbaker76/Hackintool)** developed Hackintool, including its hardware inspection tools and kext catalog.
- **Hackintosh community contributors** shared codec dumps, tested audio paths on real hardware and documented results across macOS versions.

<sub>Downloads stay with their respective authors. No kexts are hosted here.</sub>

[![kaoskinkae · YouTube · Hackintosh España](https://raw.githubusercontent.com/kaoskinkae/kaoskinkae/main/assets/signature.svg)](https://www.youtube.com/channel/UC9ZWGmlQehkUruNIhNRYwBw)
