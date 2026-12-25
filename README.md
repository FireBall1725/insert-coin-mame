# MAME files for Insert Coin

Insert Coin is a Minecraft mod with arcade cabinets. The games run in MAME, a separate program. When a player says yes, the mod downloads one of the files in this repository's [release](https://github.com/FireBall1725/insert-coin-mame/releases/tag/0.289), checks its SHA-256 and unpacks it.

There are no games or ROMs here.

## Files

MAME 0.289 as a libretro core, built by the libretro project from commit [`cc989eb6`](https://github.com/libretro/mame/commit/cc989eb6a2682f4f49ed968cfe24176714c933bf). The four zips are copies of its nightly builds from December 24, 2026. Nothing in them was changed.

| File | For |
| --- | --- |
| `windows-x86_64-mame_libretro.dll.zip` | Windows, 64-bit Intel and AMD |
| `apple-osx-arm64-mame_libretro.dylib.zip` | Mac with Apple silicon |
| `apple-osx-x86_64-mame_libretro.dylib.zip` | Mac with an Intel processor |
| `linux-x86_64-mame_libretro.so.zip` | Linux, 64-bit Intel and AMD |
| `mame-0.289-cc989eb6-source.tar.gz` | The source code all four were built from |

`SHA256SUMS` lists the checksum of each file.

libretro replaces its nightly builds every day. The copies stay here so that every player gets the same version.

## Livery template

[`insert_coin_livery_template.zip`](https://github.com/FireBall1725/insert-coin-mame/releases/tag/livery-template) is for painting your own arcade cabinet. It holds a layered PSD, the same guides as a PNG, a blank sheet, a one-page guide and a finished livery. It isn't part of MAME, and the licence below doesn't cover it.

## Licence

MAME as a whole is under the GNU General Public License, version 2 or later. [COPYING](COPYING) has its licence text, and the source archive holds the licence of every part. `Makefile.libretro` in the source archive builds the core.

MAME is a registered trademark of Gregory Ember. This repository isn't part of the MAME or libretro projects, and neither of them endorses it. Please don't send them problems with the mod; open an issue here instead.
