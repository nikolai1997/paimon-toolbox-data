# paimon-toolbox-data

Public remote data for Paimon Toolbox.

## Endpoint

App-facing manifest:

```txt
https://nikolai1997.github.io/paimon-toolbox-data/manifest.json
https://nikolai1997.github.io/paimon-toolbox-data/metadata.json
```

## Data Sources

This repository publishes generated app data derived from public Genshin Impact
resources, including:

- Public character, weapon, material, and character talent-cost metadata from the open-source
  [genshin-db](https://github.com/theBowja/genshin-db) project.
- Public gacha event metadata from the open-source
  [Snap.Metadata](https://github.com/SnapHutaoRemasteringProject/Snap.Metadata)
  project.
- Public announcement and event information from official Genshin Impact
  web endpoints.

## Privacy

All files in this repository are intended to be public. Do not add account
cookies, private tokens, personal game accounts, or private user data.

## Released-data fallbacks

`data/manual/live-data-fallbacks.json` backfills released items that are not yet
present in the configured sources. Once the upstream entry is present it takes
priority (complete upstream banner entries take priority over fallbacks).

The 7.3 phase-one banner lineup and end date come from the [official wish
announcement](https://genshin.hoyoverse.com/zh-tw/news/detail/168308). The first
phase starts after maintenance; the fallback start uses the scheduled
maintenance end (11:00 UTC+8), not an observed server opening time.
Character materials were cross-checked against the released
[Anastasya](https://genshin.ch/c/10000149/zh) and
[Danica](https://genshin.ch/c/10000147/zh) game data, with the official
[7.3 update notes](https://ys.mihoyo.com/main/news/detail/168367) for release scope.
