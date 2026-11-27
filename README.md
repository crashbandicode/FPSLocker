# FPSLocker

Set game FPS and display refresh rates on Nintendo Switch. This fork also remembers each monitor's refresh-rate preferences and display-warning acceptance.

## Current release

**FPSLocker 3.5.0-monitor.1** (2026-10-27) for players saving refresh rates on a docked display. [Download](https://git.syntaxbyexample.com/intpa/FPSLocker/releases/tag/3.5.0-monitor.1).

This fork of [FPSLocker 3.5.0](https://github.com/masagrator/FPSLocker) saves manual refresh rates and warning acceptance per display.

### What you need

| Thing | Upstream | Our fork | What the fork changes |
| --- | --- | --- | --- |
| Switch firmware (SaltyNX minimum) | [10.0.0 or newer](https://en-americas-support.nintendo.com/app/answers/detail/a_id/22525) | — | — |
| Atmosphère | [latest](https://github.com/Atmosphere-NX/Atmosphere/releases/latest) | [RO cleanup](https://git.syntaxbyexample.com/intpa/atmosphere-ro-cleanup-p1) | Cleans up a failed module load. |
| SaltyNX | [2.1.3-monitor.1](https://git.syntaxbyexample.com/intpa/SaltyNX/releases/tag/2.1.3-monitor.1) | — | — |
| Overlay menu | [Ultrahand for Tesla](https://github.com/ppkantorski/Ultrahand-Overlay/releases/latest) | — | — |

### Install

1. Exit the game and overlay. Back up existing copies of the files listed below.
2. Open `FPSLocker-3.5.0-monitor.1-sd.zip` and merge its runtime files into the SD root. Keep `README.txt`, `manifest.json` and `SHA256SUMS.txt` on your computer. The loose `FPSLocker.ovl` is an alternative to the ZIP.
3. Check the destination:
   - `sd:/switch/.overlays/FPSLocker.ovl`
4. Install the matching [SaltyNX 2.1.3-monitor.1](https://git.syntaxbyexample.com/intpa/SaltyNX/releases/tag/2.1.3-monitor.1) and reboot.
5. In FPSLocker, turn off Docked Display Sync and choose your preferred refresh rate once.

**Update** — Replace only the listed files. Keep settings, exclusions, flags, clock profiles and other plugins.

**Uninstall** — Restore the backed-up files, or remove the listed files if newly installed. Reboot.

### What changed

| Change | Guide |
| --- | --- |
| Saves refresh rates separately for each monitor and resolution. | [Display preferences](https://git.syntaxbyexample.com/intpa/FPSLocker/src/tag/3.5.0-monitor.1/docs/FORK.md) |
| Remembers accepted display warnings and prompts again for a new monitor. | [Display preferences](https://git.syntaxbyexample.com/intpa/FPSLocker/src/tag/3.5.0-monitor.1/docs/FORK.md) |
| Preserves other settings and reports failed changes. | [Display preferences](https://git.syntaxbyexample.com/intpa/FPSLocker/src/tag/3.5.0-monitor.1/docs/FORK.md) |

### Tested on

| Feature | Hardware | Eden |
| --- | --- | --- |
| Matched pair, Erista Switch, 120 Hz display and 60 FPS game | Yes | No |
| Saves refresh rates separately for each monitor and resolution. | No | No |
| Remembers accepted display warnings and prompts again for a new monitor. | No | No |
| Preserves other settings and reports failed changes. | No | No |

“No” means the release records no separate test for that feature.

### Known limits

Individual monitor, resolution and reconnect cases have no separate console result. Use one FPS-control method. Docked OLED 120 Hz also needs [sys-dock](https://github.com/masagrator/sys-dock/releases/latest). [Display preferences](https://git.syntaxbyexample.com/intpa/FPSLocker/src/tag/3.5.0-monitor.1/docs/FORK.md).

## Usage

### Change game FPS

1. Start a supported game and open FPSLocker. Confirm **NX-FPS plugin is running**.
2. Choose an FPS target. If the game needs a patch, connect to the internet and use **Advanced settings**:

   ```text
   Check/download config
             ↓
   Convert config to patch file
             ↓
   Restart game → Set FPS target
   ```

   Configs must match the game version and be available in [FPSLocker Warehouse](https://github.com/masagrator/FPSLocker-Warehouse).
3. If NVN reports **Set/Active/Available buffers: 2/2/3**, select **Set Buffering → Triple (force)**. Follow any restart prompt.

| Control | Handheld | Docked |
| --- | --- | --- |
| FPS target | 15–60 FPS, in steps of 5 | 15–60 FPS, plus enabled monitor rates above 60, up to 120 |
| Manual refresh rate | 40–60 Hz; OLED: 45–60 Hz | Allowed rates for the current display/link, up to 120 Hz |
| Display Sync | While a game runs, chooses a matching refresh or supported multiple. Hides manual Hz controls while enabled. | Same behavior, controlled separately |

Higher targets still depend on game performance and engine limits. [Full controls, patch errors and buffering guidance](docs/USAGE.md).

### Remember a monitor's refresh rate

1. Open **Display settings** and choose **Accept** when prompted.
2. Turn **Docked Display Sync off** for an independent display rate, such as a 120-Hz display with a 60-FPS game target.
3. Use **Change refresh rate** to select a supported rate. Configure **Docked Settings → Allowed refresh rates** if needed.

A successful selection saves the monitor's EDID profile, with separate 1080p and 720p values. On reconnect or resume, SaltyNX restores a valid saved rate once the link stabilizes. A new monitor starts with its own settings and warning; handheld acceptance is separate. Display Sync takes priority when enabled.

### Find an option

| Menu | Use it for |
| --- | --- |
| **Advanced settings** | Game patches, buffering, Window Sync Wait and halting an unfocused game |
| **Display settings** | Refresh rate, Display Sync, handheld HOME-menu behavior and display tests |
| **Docked Settings** | Monitor allowlists, under/overclock wizards, link information and docked policies |
| **Games list** *(no game running)* | Delete saved settings or patches for one game or **All** |
| **Force English language** *(no game running)* | Override the UI language; an overlay update resets this choice |

Languages: English, German, French, Russian, Brazilian Portuguese, Simplified Chinese and Traditional Chinese.

## Reference

- [Usage reference](docs/USAGE.md): every control, configuration paths and handheld/docked display notes.
- [Game compatibility](docs/COMPATIBILITY.md): Window Sync Wait and double-to-triple-buffer results.
- [Fork and hardware test record](docs/FORK.md): exact versions, source commits and test scope.
- Host checks: `make -C tests test` (C++23; Linux file-I/O fault tests).

## Credits and license

Fork of [masagrator/FPSLocker](https://github.com/masagrator/FPSLocker) 3.5.0, under the original [GNU GPL v2 license](LICENSE).

<details>
<summary>Upstream contributors and translations</summary>

Thanks to:
- ~WerWolv for creating Tesla environment
- ~cucholix + ~Monked for tests
- ~CTCaer for info about Samsung OLED panels
- ~NaGa for tests on Retro Remake SUPER5 display and providing a Switch OLED unit
  - and backers: Jorge Conceição, zany tofu, Lei Feng, brandon foster, AlM, Alex Haley, Stefano Bigio, Le Duc, Sylvixor x
- Anonymous contributor who found how to unlock the full refresh-rate range for Switch OLED while docked

Translations:
- German: ~Lightos_
- French: ~ganonlebucher
- Russian: ~usagi, ~redraz
- Brazilian Portuguese: ~Fl4sh
- Simplified Chinese: ~Soneoy, ~Tone Darkwell
- Traditional Chinese: [david082321](https://github.com/david082321)

Upstream notes that Claude was used to generate the host tester and add Aarch32 support to its asmjit fork.

</details>
