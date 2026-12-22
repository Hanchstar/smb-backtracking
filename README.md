# Super Mario Bros. Backtracking

**Turn around and scroll left in all 32 levels of the original NES game.** Missed a power-up? Run back for it. Took a shortcut? See what you skipped.

**[Download v1.0.2 (IPS + instructions)](https://github.com/Hanchstar/smb-backtracking/releases/download/v1.0.2/SMB-Backtracking-v1.0.2.zip)** · [Watch the 1-1 demo](https://x.com/Hanchstar/status/2134433736368550005) · [@Hanchstar on X](https://x.com/Hanchstar)

<p align="center">
  <img src="media/backtracking.gif" width="480" alt="In World 1-1, Mario stomps a Goomba, turns left, jumps back over two pipes and runs right again as the camera follows.">
</p>

## New in v1.0.2

- Holding Left at the edge of the screen no longer nudges the camera right.
- Goombas from 1-1 no longer appear at the exits of 1-2, 2-2, 4-2 and 7-2.
- Returning to a castle no longer creates duplicate flags that crowd out enemies.
- The ground under arrival vines stays solid when you come back.
- Backtracking through the maze in 8-4 no longer jumps the camera four screens.

## Play it

Upgrading from an earlier version? Apply the new patch to a fresh copy of the original game.

1. Start with your own clean, standalone copy of **Super Mario Bros. (Japan, USA)**, also known as **Super Mario Bros. (World)**. Check the file against the table below. IPS patchers can apply a patch to the wrong game without warning.
2. Unzip the download. In an IPS patcher, select your original `.nes` file and `SMB-Backtracking-v1.0.2-5BAFF456.ips`. Save the result as a new `.nes` file.
3. Open the patched file in an NES emulator and start fresh. Old save states and address-based cheats can cause problems.

## Can you collect the same 19 coins twice?

In 1-1, go down the fourth pipe, grab every coin and leave through the side pipe. Run left all the way back to the entrance and drop in again.

| First visit · 19 coins | Same room on the way back · 0 coins |
| :---: | :---: |
| ![Fire Mario entering the bonus room with three rows of coins and 2 on the counter](media/coin-room-first.png) | ![Fire Mario returning to the empty room with 21 on the counter](media/coin-room-return.png) |

## Check your copy

Use the **40,976-byte iNES file**, including its 16-byte header. The patch expects that header in place. Avoid the separate PAL version, Duck Hunt multicarts and previously modified copies.

| CRC32 | Original | Patched v1.0.2 |
| --- | --- | --- |
| Complete .nes file | `3337EC46` | `5BAFF456` |
| Game data only (PRG + CHR) | `D445F698` | `BCDDEE88` |

The game data matches the **HVC-SM-0** chips documented for the [Japanese Famicom](https://nescartdb.com/profile/view/1669/super-mario-bros) and [US NES](https://nescartdb.com/profile/view/270/super-mario-bros) cartridges. Compare the [full file checksum](https://www.6502disassembly.com/nes-smb/) even if the [World label](https://wiki.no-intro.org/index.php?title=Aftermarket_Guide) matches.

<details>
<summary>SHA-256 checksums</summary>

```text
Original .nes   f61548fdf1670cffefcc4f0b7bdcdd9eaba0c226e3b74f8666071496988248de
Patched .nes    bef5b46fcf2a95135847d6ac9689f2b77f2eb75dc5f34236b305d74dfb071995
IPS patch       048130274fd04e1e5f2c24bdc36a2c4c5828bd09d74d11c09152f55be9e7739f
```
</details>

## How it fits

The patch keeps **Mapper 0 (NROM)** and all **40,960 bytes of ROM** (32 KiB of program code and data, 8 KiB of graphics). It adds no cartridge RAM. Shorter 6502 routines and shared code make room for the camera and level redraw logic. The original graphics, level layouts and enemy placement data stay intact.

- Enemies can return as you scroll. The original five enemy slots limit how many can appear at once.
- The game remembers collected coins and used blocks in up to 47 distinct combinations of room, page and row. Several changes on the same row can share a slot. If all slots fill, changes in a new row can reappear when you return.
- Some scripted exits and warp destinations remain one-way.

## Testing and feedback

A controller replay in JSNES cleared all 32 levels without a death. Another 163 routes covered detours, pickups and transitions. A player [confirmed v1.0 on a physical NES with an NROM board](https://github.com/Hanchstar/smb-backtracking/issues/1). The v1.0.2 fixes have been tested in emulation.

If you try it on a real NES, [show me a clip on X](https://x.com/Hanchstar). To [report a bug](https://github.com/Hanchstar/smb-backtracking/issues), include the level, your emulator or hardware, and the steps that triggered it. Please leave ROMs out of reports.

Unofficial fan patch by [Hanchstar](https://x.com/Hanchstar). No game ROM is included.
