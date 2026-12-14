# Changelog

## [Unreleased]

### Fixed

- A ship with several playing boomboxes and long song names still syncs to everyone; the state is sent in fragments now.
- Dependabot's NuGet update checks no longer fail trying to reach Thunderstore.

## [0.1.0] - 2026-10-30

- First release. Songs from every pack's `mortar/boombox` folder (`Custom Songs` still read) and from `BepInEx/Custom Songs/Boombox Music`, played in
  place and kept in step for everyone. Q and E change song, looking at it shows what's playing, and it picks up where
  it stopped when turned back on. Settings for the game's songs, playing in order and a new song on each turn-on.
