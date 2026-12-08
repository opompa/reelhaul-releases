# ReelHaul — Windows installers

This repository holds **only the installers** for ReelHaul, a Windows app that saves videos from the apps you already
use into one folder, with one licence. There is no source here on purpose: the source stays private, and this
repository exists so that a person with no GitHub account at all can download the app.

## Getting it

Open the **Releases** page of this repository and take the newest release's
`ReelHaul_<version>_x64-setup.exe`. Each release carries that installer, the same program as an `.msi` for
deployment tools, the digest of each in the release notes, and a small `latest.json` feed plus the signatures the
app checks updates against.

The setup file is small - a few megabytes - because the download engine the app needs and the video tools it
occasionally needs are fetched by the app itself, when they are needed.

Every release installs for the signed-in user only - no administrator rights, no changes to other accounts on the
PC. Windows asks nothing about a Microsoft account. The first run creates its own folder at
`%LOCALAPPDATA%\ReelHaul`, and that is where the download engine, the site rules and its log live.

## How it updates itself

From release **v0.1.1** onward, ReelHaul keeps itself current. At open it reads the `latest.json` feed published
with each release; when a newer version exists the window says so in plain words, and taking it downloads the new
installer, checks its signature against a key compiled into the app, installs it quietly and reopens on the new
version. The download engine and the site rules update on their own schedules, described below.

## Why the download is small

ReelHaul does its work with three parts that update on different clocks:

- the **app window**, which is what you install — this repository's job;
- the **download engine**, a separate program the app keeps current on its own, and swaps as a single file;
- the **site rules**, a small script the app fetches at open and replaces as a single file.

Because the last two are fetched, a fix for a site that changed does not need a new installer, and does not need you to
do anything. The rules live in a separate public repository, `reelhaul-channel`, whose channel file names an immutable
tag, so an installed app either receives exactly the bytes its digest describes or it keeps running on the set it
already has.

## Versions

Each release is tagged `v0.1.0`, `v0.1.1`, `v0.1.2` and so on, and the tag is where the published files came from.
A release is never deleted: older versions stay downloadable, because deleting a release on GitHub deletes its
files too.

Built on this machine with Tauri 2 on Windows; the app itself is written in Rust with a web front end.
