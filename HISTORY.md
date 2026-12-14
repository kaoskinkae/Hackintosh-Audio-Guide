# Audio driver timeline

[Back to the comparison](README.md) · [Package evidence](PACKAGES.md)

Repository creation, the first public reference we found and a release date describe different events. Where the original development date is unknown, the table identifies the event we can verify.

| Date | Milestone | Evidence |
| --- | --- | --- |
| March 2006 | AppleHDA already appeared in Intel Mac audio troubleshooting. Apple's internal creation date is unknown. | [Contemporary InsanelyMac discussion](https://www.insanelymac.com/forum/topic/11202-sigmatel-high-definition-audio-intel-945-chipset/) |
| 17 Oct 2009 | VoodooHDA registered on SourceForge. The project predates its current GitHub repository. | [SourceForge project history](https://sourceforge.net/projects/voodoohda/) |
| 7 Mar 2016 | The AppleALC GitHub repository was created. AppleALC patches Apple’s audio stack. | [Acidanthera repository metadata](https://api.github.com/repos/acidanthera/AppleALC) |
| 3 Dec 2022 | CloverHackyColor’s VoodooHDA repository and its 3.0.2 GitHub release appeared. | [GitHub metadata](https://api.github.com/repos/CloverHackyColor/VoodooHDA) · [3.0.2](https://github.com/CloverHackyColor/VoodooHDA/releases/tag/Release302) |
| 27 Jun 2026 | Daniel Maldonado / MaLd0n announced HDAUniversal on Olarila. | [Announcement and project credits](https://olarila.com/topic/46593-hdauniversal-applehda-like-audio-kext-for-macos-tahoe-and-hackintosh-systems/) |
| 18 Sep 2026 | VoodooHDA 3.6.8 included an Intel HDMI connection-list change credited to Zenith432. | [Release368](https://github.com/CloverHackyColor/VoodooHDA/releases/tag/Release368) |
| 13–14 Oct 2026 | laobamac created the SimpleHDA GitHub repository on the 13th and published v1.0.0 on the 14th. | [Metadata](https://api.github.com/repos/laobamac/SimpleHDA) · [First release](https://github.com/laobamac/SimpleHDA/releases/tag/v1.0.0) |
| 12 Nov 2026 | Olarila directory timestamp for the 1.0.1 archive. Its internal version differs. | [Directory](https://olarila.com/files/macOS-Applications/HDA-Universal/) |
| 22 Nov 2026 | SimpleHDA 1.0.2 required both Lilu and AppleALC. | [Tagged documentation](https://github.com/laobamac/SimpleHDA/blob/v1.0.2/README.en.md) |
| 6 Dec 2026 | SimpleHDA 1.0.3 bundled the AppleALC core and an alternative VoodooHDA backend. | [Tagged documentation](https://github.com/laobamac/SimpleHDA/blob/v1.0.3/README.en.md) |
| 13 Dec 2026 | chris1111 created IOAudioHDA’s public repository, announced it on InsanelyMac and released 1.0.0. | [Metadata](https://api.github.com/repos/chris1111/IOAudioHDA) · [Announcement](https://www.insanelymac.com/forum/topic/363529-ioaudiohda-native-hd-audio-from-the-bootloader/) · [1.0.0](https://github.com/chris1111/IOAudioHDA/releases/tag/v1.0.0) |
| 14 Dec 2026 | IOAudioHDA 1.0.1 changed hardware startup timing and addressed audio noise. | [Release notes](https://github.com/chris1111/IOAudioHDA/releases/tag/v1.0.1) |

The comparison excludes development builds [SimpleHDA 1.0.4 alpha](https://github.com/laobamac/SimpleHDA/releases/tag/v1.0.4-alpha) and [VoodooHDA 3.7.1 alpha](https://github.com/CloverHackyColor/VoodooHDA/releases/tag/v3.7.1-alpha) from the main dependency table.
