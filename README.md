# SpongeyJon Hit List

<img src="docs/logo.png" width="72" alt="SpongeyJon logo" />

A local-first Twitch Channel Points "hit list" for streamers, built around SpongeyJon's mark and its orange → red → amber palette.

Viewers spend channel points to vote names onto a ranked board. Every accepted redeem updates the OBS overlay, fires a customizable alert, and plays a sound. The streamer runs the whole thing on their own PC — no hosting, no webhooks, no cloud database. A prize wheel picks the weekly giveaway from the community's prize lists.

![Connect screen](docs/connect.png)

## Download

Grab the latest installer from the [**Releases**](https://github.com/nexis84/HitList/releases) page — everything you need ships there.

## Quick setup

1. Run the installer (or the portable build) from [Releases](https://github.com/nexis84/HitList/releases).
2. Log in with your Twitch account and follow the in-app setup guide.
3. Add the overlay sources to OBS from the app's **Overlay** and **Wheel** tabs.

## What it does

- Viewers redeem channel points to add targets and vote them up the ranked board, with EVE character portraits and IGN gatechecking.
- Animated alerts, bundled voice lines, and chat announcements for new targets, votes, new #1s, and treason.
- Weekly reset with a **Hit Approved** stamp, EVE mail to the winner, exports, and a prize wheel giveaway drawn from community prize lists.
