# Package checks · 14 December 2026

[Comparison](README.md) · [History](HISTORY.md)

The four downloadable archives were inspected without installing or running them. AppleHDA belongs to macOS and was excluded from the archive check.

| Source archive | Bundle identifier | CFBundleVersion |
| --- | --- | --- |
| [VoodooHDA.kext-368.zip](https://github.com/CloverHackyColor/VoodooHDA/releases/download/Release368/VoodooHDA.kext-368.zip) | `org.voodoo.driver.VoodooHDA` | 3.6.8 |
| [SimpleHDA-Tahoe-v1.0.3-RELEASE.zip](https://github.com/laobamac/SimpleHDA/releases/download/v1.0.3/SimpleHDA-Tahoe-v1.0.3-RELEASE.zip) | `cn.laobamac.SimpleHDA` | 1.0.3 |
| [HDAUniversal-1.0.1-Release.zip](https://olarila.com/files/macOS-Applications/HDA-Universal/HDAUniversal-1.0.1-Release.zip) | `org.olarila.driver.HDAUniversal` | **1.0.46** |
| [IOAudioHDA-1.0.1.zip](https://github.com/chris1111/IOAudioHDA/releases/download/v1.0.1/IOAudioHDA-1.0.1.zip) | `com.chris1111.IOAudioHDA` | 1.0.1 |

The Olarila archive contains HDAUniversal.pkg. Both version fields in the kext inside its payload read 1.0.46. Only SimpleHDA listed Lilu in OSBundleLibraries. Embedded components and runtime behavior require reading the project documentation as well.

## SHA-256

The three GitHub ZIP hashes matched the release metadata. The Olarila hash is a local observation for this download. A replacement under the same filename can have a different hash.

```text
9aaa01b245f4827b2de5edfdc028700b9bc8823f03bfb1daf280b8571f88adb0  VoodooHDA.kext-368.zip
b7876d9dc18da056d9dd9467fc4a2efc6bc8b64daeccf6a023770096c0a8dc3e  SimpleHDA-Tahoe-v1.0.3-RELEASE.zip
0404caa835adfc3cb09a80cdc2392276a8b3fc284288efd783353db25d9e7d4d  HDAUniversal-1.0.1-Release.zip
dded17115398ea160ccb3056dd65a356d18f8b4b64a2b4f37ba58427224ed2e0  IOAudioHDA-1.0.1.zip
```

## Hardware test sheet

Record the macOS build, controller, codec, layout, driver version and installation method. Use the same audio file and volume. Record pass, fail or untested for each item.

- Speakers and line out, including left and right channels
- Headphone insertion, removal and speaker muting
- Internal microphone and headset microphone
- Volume, mute and background noise at idle
- HDMI or DisplayPort separately from analog audio
- Sleep, wake, reboot and a cold start

Remove serial numbers and personal identifiers before sharing results.
