# RedvsBlue Pack (public distribution)

Public download mirror for the **Foxcraft Red vs Blue resource pack**: menus, lobby hotbar, scoreboard and loot crates.
This repo holds **only the built pack zip**, published as GitHub Releases so Minecraft clients can fetch it anonymously
over GitHub's CDN.

The pack **source** (textures, models, fonts, build tooling) lives in the private `mcfoxcraft/RedvsBlue-Resource-Pack`
repo. Don't edit anything here by hand: releases are made from that source by `./release-pack.sh vX.Y.Z`.

## Current release

**[v1.0.0](https://github.com/mcfoxcraft/RedvsBlue-Pack/releases/tag/v1.0.0)**, SHA-1
`97261b2ded69f6a64d8be809e7b955f7b56fa646`. For Java 1.21.4 and newer.

## Serving it

```properties
resource-pack=https://github.com/mcfoxcraft/RedvsBlue-Pack/releases/download/v1.0.0/redvsblue-resourcepack.zip
resource-pack-sha1=97261b2ded69f6a64d8be809e7b955f7b56fa646
resource-pack-id=b48ba020-7fdd-3439-bcb9-18ea951b9392
require-resource-pack=false
```

The menus, hotbar and scoreboard also need `theme.enabled: true` in the RedvsBlue plugin's `config.yml`.

`resource-pack-id` is the same value the other Foxcraft servers use, so switching servers replaces the pack instead of
stacking a second one on it.
