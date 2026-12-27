Duke Nukem 3D for the New Nintendo 3DS with stereoscopic 3D from the 3D slider: a work in progress, not played from start to finish. **No game data is included.**

This is [AlexanderV387's 3DS port](https://github.com/AlexanderV387/NBlood/tree/n3ds) of EDuke32 with 3D added. The port itself is their work. The 3D is offered to them as a [pull request](https://github.com/AlexanderV387/NBlood/pull/1).

You need:

- a New 3DS, New 3DS XL or New 2DS XL with custom firmware. The original 3DS / 3DS XL / 2DS has not been tested.
- `DUKE3D.GRP` from your own copy of the game, in `/3ds/eduke32/`
- `/3ds/dspfirm.cdc` for sound (dumped with DSP1)

Pick one:

- `duke3d.cia` puts the game on the HOME menu: install it with FBI. It has the same title ID as AlexanderV387's CIA, so it replaces that one. Settings and saves stay in `/3ds/eduke32/`.
- `duke3d.3dsx` starts from the Homebrew Launcher: copy it to `/3ds/`

**To see the 3D:** choose the GPU renderer in Options > Nintendo 3DS, then push the 3D slider up. The software renderer, which is the default, has no 3D. The top screen is 400 pixels wide in 3D and 800 without. How to adjust the depth is in [STEREO.md](https://github.com/KClough/NBlood/blob/stereo-3d-release/platform/3DS/STEREO.md).

**Smoother picture:** this version adds 2x anti-aliasing, smaller copies of the textures for the distance, and smooth textures by default. If it runs slowly, turn off Anti-aliasing in Options > Nintendo 3DS. Set Textures to Nearest there for the original sharp pixels.

What has been tested: a CIA built from this same code just before the release works on my New 3DS. Mirrors and the security camera screens have not been tested in 3D, and the frame rate has not been measured.

Please report problems with the 3D as [GitHub issues](https://github.com/KClough/NBlood/issues).

"Build Engine & Tools" Copyright (c) 1993-1997 Ken Silverman. Ken Silverman's official web site: "http://www.advsys.net/ken". See the included license file "BUILDLIC.TXT" for license info. The rest is under the GPL, version 2 (`GPL-2.0.txt`). Free of charge, for non-commercial use only.
