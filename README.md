<meta name="google-site-verification" content="1XRTM7wCfx4QrlSGQ3EKB2bu7k3_25TyJtZ-U3B2Lw0" />

SpiritFone is a free WINDOWS program (NOT FOR ANDROID OR IOS) for ITC / EVP research. It is free of charge and will remain so. 

This project has been a long and arduous process, but it has finally come to fruition. Now everyone can listen to Spirit in real time - no radio, no pre-recorded audio, no estes method, none of that is required with SpiritFone. Just install it and listen to them speak. Even converse with them (but PLEASE be respectful). Then tweak the settings as you wish. Create your own presets, share them with others. If you mess it up, then just re-apply the SpiritFoneDefault preset. 

Enjoy!

THIS PROGRAM IS FOR WINDOWS ONLY. IT IS NOT FOR ANDROID OR IOS.

<img width="1910" height="1150" alt="Screenshot 2026-11-04 105747" src="https://github.com/user-attachments/assets/fe86492b-3715-47dc-a233-f2e01b7580b8" />

<img width="1288" height="734" alt="Spectrogram_2026-11-04_10-28-33" src="https://github.com/user-attachments/assets/34b32bd0-2e72-4974-823e-97a79ba14c4f" />


## What is in this repository

| Item | Where |
|---|---|
| The SpiritFone WINDOWS installer | the **Releases** page (right-hand side of this page) |
| Complete source code of the LSP Plugins version used by SpiritFone | `LSP-Plugins/lsp-plugins-src-1.2.35.tar.gz` |
| The one build file that differs from that source | `LSP-Plugins/plugins.mk.SpiritFone-build` |
| SpiritFone's own license | `SpiritFone License.txt` |
| License texts and notice | `LSP-Plugins/COPYING.LESSER.txt`, `LSP-Plugins/COPYING.txt`, `LSP-Plugins/NOTICE.txt`, `DeepFilterNet/LICENSE-MIT.txt` |

The source code of SpiritFone itself is not in this repository. 

## SpiritFone license

SpiritFone is free, for personal, non-commercial use only. The full license is
in [SpiritFone License.txt](SpiritFone%20License.txt). In short: nobody may sell
SpiritFone or charge for it, it is available only from this repository, and it
may not be copied or shared for other people. The third-party software listed
below is not covered by the SpiritFone license: each program stays under its own
existing terms and conditions.

## Third-party software and licenses

SpiritFone includes, or works with, the software below. All names and
trademarks belong to their owners.

**LSP Plugins (included).** The Multiband Expander and Multiband Compressor in
the Vocal Lift card come from LSP Plugins version 1.2.35 by the Linux Studio
Plugins Project, built unmodified for Windows 64-bit into `lsp-plugins.dll`
(only the list of plug-ins to build was shortened). LSP Plugins is licensed
under the GNU Lesser General Public License version 3 (LGPLv3). The complete
source code is in this repository's `LSP-Plugins` folder; the license texts
and the build file are also installed with SpiritFone. SpiritFone loads `lsp-plugins.dll` from
its own folder, and you may replace it with your own build that provides the
same two plug-ins. https://lsp-plug.in/ , https://github.com/lsp-plugins/

**Voxengo SPAN (included).** SPAN.dll is copyright Voxengo (Aleksey Vaneev).
It is redistributed unmodified with Voxengo's written permission, on the
condition that SpiritFone remains free of charge. The permission is installed
with SpiritFone. https://www.voxengo.com/product/span/

**DeepFilterNet (included).** DeepFilterNet by Hendrik Schroeter, with its
stock model, is used for voice extraction. It is dual-licensed under the
MIT License or the Apache License 2.0, at the user's option. SpiritFone uses
it under the MIT License; the license text, with the copyright notice
"Copyright (c) 2021 Hendrik Schröter", is in the `DeepFilterNet` folder of this
repository and is installed with SpiritFone.
https://github.com/Rikorose/DeepFilterNet

**Cockos ReaFIR and ReaEQ (NOT included, downloaded at install).** The ReaPlugs
license does not allow redistribution, so SpiritFone does not contain them.
ReaFIR is required for SpiritFone to work properly (ReaEQ is optional). The
SpiritFone installer offers to download Cockos' own 64-bit ReaPlugs installer
from reaper.fm and runs it normally, so you install it under Cockos' own
terms. https://www.reaper.fm/reaplugs/

## Where to get SpiritFone

Go to the **Releases** page of this repository and download
`SpiritFone-Setup-1.0.3.exe`. Run it and follow the installer.
https://github.com/pkshadygrove/SpiritFone/releases/tag/v1.0.3

### What is new in v1.0.3

- **Mute.** A **Mute** button at the right-hand end of the OUTPUT header, and
  the shortcut **Ctrl+Alt+M**, silence the sound sent to your speakers or
  headphones without stopping SpiritFone. Recordings still contain the sound.
  Mute is not saved in presets; SpiritFone always starts unmuted.
- **Mic Only.** A checkbox under Start Recording. When ticked, a recording
  saves only what the default microphone hears (the speakers' sound plus you
  talking). No internal recording is made. Ticking it also turns on Microphone
  Access.
- **12-hour clock.** The time markers inside the recordings now show the clock
  time with AM or PM, for example `0:00:15 @ 2:35:42 PM`.
- The User Guide has been updated for these changes.

## Credits

This work is based upon the foundational work of the following pioneers in the field of ITC research: Konstantin Raudive, Friedrich Jürgenson, Anabela Cardoso and others. A limitless amount of credit must also be given to those who followed those pioneers; Ron & Lourdes Yacovetti and Tony & Cherie Rathman, for without them, this project would not exist. Thank you.
