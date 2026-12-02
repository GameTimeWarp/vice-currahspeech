# VICE 3.10 with Currah Speech 64 emulation (unofficial build)

**This is not an official VICE release.** It is [VICE 3.10](https://vice-emu.sourceforge.io/) with Currah Speech 64 cartridge emulation added by Paladin/Hackersoft (assisted by Claude, Anthropic AI) in December 2026. The VICE team did not make, review or test these changes.

**Please report problems here (Issues tab), not to the VICE team.** If a problem also happens in an official VICE build, report it to them as usual.

## What it adds

- **Currah Speech 64:** the General Instrument SP0256-AL2 speech chip at `$DE00`, as used by games such as Gryphon.
- **The cartridge's BASIC extension ROM:** `INIT`, `SAY`, `KON`, `KOFF`, `BYE`, `SP%`.
- **A settings page** in Settings > Cartridges > Currah Speech 64: enable, ROM files, volume, chip clock.
- **Command-line options:** `-currahspeech`, `-currahspeechvolume`, `-currahspeechclock`, `-currahspeechrom`, `-currahspeechbasicrom`.

Everything else is plain VICE 3.10. The window title, the About dialog, the log and `-version` all say "currahspeech, unofficial build".

## Download

Get the files from the **Releases** page:

- **`GTK3VICE-3.10-win64-currahspeech.zip`** is the 64-bit Windows GTK3 build. Unzip it and run `bin\x64sc.exe`. It includes the complete source (`source\vice-3.10-currahspeech-src.tar.xz`).
- **`mingw64-copyleft-sources-2026-12.zip`** holds the source of the GPL/LGPL libraries (GTK3 and others) whose DLLs come with the build. They are unmodified MSYS2 packages.

## ROM files are NOT included

The speech chip ROM and the cartridge ROM are copyrighted by their makers and are not part of VICE or of this project. Put your own dumps in the `C64` folder:

| File | Size | CRC32 | What it is |
|---|---|---|---|
| `sp0256-al2.bin` | 2048 | `b504ac15` | SP0256-AL2 internal ROM (the dump MAME uses) |
| `currah-speech64.bin` | 8192 | `e3f8abd0` | cartridge ROM GI R09864 "778R01" |

- **Without `sp0256-al2.bin`** the cartridge can't be enabled.
- **Without `currah-speech64.bin`** only the speech chip is there. That is enough for games that drive the chip directly, but `INIT`/`SAY` need the cartridge ROM.

Please don't post ROM files in issues.

## Quick test

```
init
say "hello"
say "[helu(oo)]"
```

Inside `[ ]`, one letter is one allophone and longer names go in `( )`. In VICE, paste these in lower case.

## Source

- [`vice-3.10-currahspeech.patch`](vice-3.10-currahspeech.patch) holds every change against the official `vice-3.10` source.
- The full patched source tree and the build script are in the release zip.
- Every changed VICE file has a "Modified December 2026" note at the top.

## Credits

- **VICE:** the VICE team, https://vice-emu.sourceforge.io/
- **SP0256 core:** Joseph Zbiciak (jzIntv), as modified by Michel Bernard ([GmEsoft/SP0256_CTS256A-AL2](https://github.com/GmEsoft/SP0256_CTS256A-AL2)), GPL v2 or later
- **Cartridge behaviour:** documented from MAME's c64 `currah_speech` driver (Curt Coder). No MAME code is used.
- **Currah Speech 64 changes and Windows build:** Paladin/Hackersoft
- **Assisted by:** Claude (Anthropic AI)

## Licence

VICE and these changes are licensed under the GNU General Public License, version 2 or (at your option) any later version; see [LICENSE](LICENSE). There is **no warranty**. The bundled third-party DLLs keep their own licences; see `THIRD-PARTY.txt` in the release zip.
