# Custom patches for YouTube

This is my fork of [Morphe Patches](https://github.com/MorpheApp/morphe-patches). I use it to share two YouTube patches of my own that you install alongside the official ones. They are unofficial, so please report problems with them [here](https://github.com/GalaxyXYZ888/morphe-patches/issues/new?template=00_custom_patches.yml) and not to the Morphe team.

| Patch | What it does |
|---|---|
| [Keyword filter rules](../docs/custom-patches/keyword-filter-rules.md) | Lets the Morphe keyword filter combine words with AND, OR and NOT. You can hide GTA 6 spoilers and still see other GTA 6 videos. |
| [Disable video frame rate matching](../docs/custom-patches/disable-video-frame-rate-matching.md) | Fixes phones that drop to 60 Hz or lower while a video plays and stay there when you touch the screen. |

## Install

1. Download the `.mpp` files you want from the [releases page](https://github.com/GalaxyXYZ888/morphe-patches/releases).
2. In Morphe Manager or [Morphe Desktop](https://github.com/MorpheApp/morphe-desktop), add each file as a local patch source. Keep the official Morphe source turned on.
3. Select these patches along with the official ones you normally use. Keyword filter rules also needs the official `Hide layout components` patch.
4. Patch YouTube and install it.

Add the downloaded files, not the URL of this repository. The `patches-bundle.json` here comes from upstream and points to the official patches.

The official patches keep updating as usual. When I release a new version of mine, remove the old local source and add the new file.

## Tested versions

Version 1.0.2 of both patches applies without errors to YouTube 21.35.448 with these official releases:

| Morphe Patches | Morphe Desktop |
|---|---|
| v2.5.0 | v2.6.3 |
| v2.8.0 | v2.9.0 |
| v2.9.0-dev.8 | v2.9.0 |

I checked how they behave on a phone with earlier builds. Other YouTube versions may work, but I haven't tried 1.0.2 on them.

## Source code and license

Each release includes the source of both patches as `.tar.gz` files. The [build guide](../docs/custom-patches/building.md) explains how to compile them.

The patches are licensed under the [GPLv3](../LICENSE), with the additional terms in the [NOTICE](../NOTICE). The rest of this repository is a copy of upstream, whose own README is [here](../README.md).
