# Provenance

## Game input (not in this repository)

- Godzilla: Destroy All Monsters Melee, GameCube `GZDE70`, SHA-256 of `main.dol`: `3ff793ebc2c082bfa27ffd6e0d70903708f747a9a5392a887acd9ba7e6dd886d`

`build.py` checks the game ID and `main.dol` before it uses a disc.

## Finished programs, version 0.1.1

| System | File | SHA-256 |
| :--- | :--- | :--- |
| Linux x86-64 | `godzilla-destroy-all-monsters-melee-gzde70-linux-x86_64.run` | `96d8c63bc5379ab4a7eb420bb7bf56f49821a0795316aa632a0699ba65c4e0fa` |
| Windows x64 | `godzilla-destroy-all-monsters-melee-gzde70-windows-x86_64.exe` | `8159ba3a82b6d3fec85c7ff4d02b2c17c0f3b96e85aa95947c82fe33f5e5f48e` |
| Android arm64 | `godzilla-destroy-all-monsters-melee-gzde70-android-arm64.apk` | `5ed8d1931b28152497805efacc54ad6f9d90d338dbfcf5ce964e4835f59a510a` |

These record how the programs were made. They don't say how far the game has been played.

## Parts fetched when building

| Part | Source | Revision |
| :--- | :--- | :--- |
| Host | https://github.com/thebabyhippo303/Kami-No-Shinden | `5edcd97a8040bb4d02544514998df20b15785244` |
| Renderer | https://github.com/thebabyhippo303/eye-of-providence | `v0.1.24` |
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
