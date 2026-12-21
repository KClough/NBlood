# Stereoscopic 3D for Duke Nukem 3D on the 3DS

This fork adds support for the 3D slider to [AlexanderV387's 3DS port](https://github.com/AlexanderV387/NBlood/tree/n3ds)
of EDuke32 (branch `stereo-3d`). It is a work in progress, tested on a New 3DS but not played from start to finish. No
game data is included.

It needs the GPU renderer. With the slider up, the rooms are drawn once for each eye and the HUD stays flat on the
screen; with it down, the picture is as in the original port.

Building is the same as for the port it is based on: `tools/3ds/build-deps.sh`, then `tools/3ds/build.sh`.

## Settings

Console variables, saved in the game's configuration:

| Variable | Default | Meaning |
|---|---|---|
| `n3ds_stereo` | 1 | 3D with the slider up |
| `n3ds_stereo_sep` | 16 | half the distance between the eyes, in map units, with the slider all the way up |
| `n3ds_stereo_conv` | 768 | the distance that sits level with the screen, in map units |
| `n3ds_stereo_near` | 640 | anything nearer stops coming further out of the screen; 0 turns this off |

## Not tested

- The frame rate with 3D on: the view is drawn twice.
- Mirrors and the security camera screens.
