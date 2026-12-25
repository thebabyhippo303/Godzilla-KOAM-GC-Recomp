# Provenance

## Game input (not in this repository)

- Godzilla: Destroy All Monsters Melee, GameCube `GZDE70`, SHA-256 of `main.dol`: `3ff793ebc2c082bfa27ffd6e0d70903708f747a9a5392a887acd9ba7e6dd886d`

`build.py` checks the game ID and `main.dol` before it uses a disc.

## Finished programs, version 0.1.0

| System | File | SHA-256 |
| :--- | :--- | :--- |
| Linux x86-64 | `godzilla-destroy-all-monsters-melee-gzde70-linux-x86_64.run` | `17e74e5ecfb7d0bc3dab76c90e1178308ea40268e022cae2493b8d6a7139bb0f` |
| Windows x64 | `godzilla-destroy-all-monsters-melee-gzde70-windows-x86_64.exe` | `76bb731f3dce1611998c3b4b794c983c014c8cbea82dbe59adf6fc26ec23ad47` |
| Android arm64 | `godzilla-destroy-all-monsters-melee-gzde70-android-arm64.apk` | `c885c3dd5c1342d9c617a4f265687b6591d81b7b89a16ac0be9b8231f75452c4` |

These record how the programs were made. They don't say how far the game has been played.

## Parts fetched when building

| Part | Source | Revision |
| :--- | :--- | :--- |
| Host | https://github.com/thebabyhippo303/Kami-No-Shinden | `5edcd97a8040bb4d02544514998df20b15785244` |
| Renderer | https://github.com/thebabyhippo303/eye-of-providence | `v0.1.23` |
| Lifter | https://github.com/thebabyhippo303/Nimbus-Lifter | `66c75eb4c045be1be1324e05ce33ac24fa9ce8c0` |
| SDL 3.4.10 | https://github.com/libsdl-org/SDL | `12b34280415ec8418c864408b93d008a20a6530687ee613d60bfbd20411f2785` (archive SHA-256) |

## Third-party files in this repository

| File | What it is | License |
| :--- | :--- | :--- |
| `launcher/src/stb_truetype.h` | Font drawing, by Sean Barrett | MIT or Unlicense |
| `launcher/src/tnrp_fonts.inc` | The Lato font, by Łukasz Dziedzic | OFL-1.1 |
| `launcher/import/src/launcher/vendor/zstd` | zstd, for compressed discs and the program's own package, by Meta Platforms, Inc. and affiliates | BSD-3-Clause |
| `launcher/import/src/launcher/vendor/lzma` | LZMA SDK, for 7z archives and compressed discs, by Igor Pavlov | LZMA-SDK-9.22 |
| `launcher/import/src/launcher/vendor/bzip2` | bzip2, for compressed discs, by Julian R Seward | bzip2-1.0.6 |
| `launcher/import/src/third_party/unrar` | UnRAR 7.3.2, opens RAR archives. It may not be used to make a RAR archiver, by Alexander Roshal | LicenseRef-UnRAR |

The icons are drawn by a program from the game's name and code. They contain no game art.
