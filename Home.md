> Published from [docs/README.md](https://github.com/rangermix/TwitchDropsMiner/blob/main/docs/README.md). To change this page, edit the source guide and open a pull request.

# Twitch Drops Miner guides

Twitch Drops Miner discovers eligible timed Twitch Drops, chooses live channels, and
tracks and claims rewards without downloading stream video or audio. Use its web
dashboard to choose games, follow progress, and manage settings.

Start with [Installation](https://github.com/rangermix/TwitchDropsMiner/wiki/Installation), then [Twitch login](https://github.com/rangermix/TwitchDropsMiner/wiki/Authentication)
and [Using the dashboard](https://github.com/rangermix/TwitchDropsMiner/wiki/Using-TDM).

| Guide | What you will find |
| --- | --- |
| [Installation](https://github.com/rangermix/TwitchDropsMiner/wiki/Installation) | Docker, Compose, source setup, persistent data, and upgrades |
| [Twitch login](https://github.com/rangermix/TwitchDropsMiner/wiki/Authentication) | Dashboard browser login, existing sessions, logout, and automatic renewal |
| [Using the dashboard](https://github.com/rangermix/TwitchDropsMiner/wiki/Using-TDM) | Game priorities, campaigns, inventory, ignored rewards, and drop history |
| [Dashboard access](https://github.com/rangermix/TwitchDropsMiner/wiki/Dashboard-access) | Optional password protection, reverse proxies, and password recovery |
| [Telegram notifications](https://github.com/rangermix/TwitchDropsMiner/wiki/Telegram-notifications) | Bot setup, testing, saved credentials, alert choices, and disabling alerts |
| [Troubleshooting](https://github.com/rangermix/TwitchDropsMiner/wiki/Troubleshooting) | Login, renewal, progress, connection, and cache problems |
| [Credits](https://github.com/rangermix/TwitchDropsMiner/wiki/Credits) | Upstream authors, translators, contributors, and project support |

These guides describe the current source tree. Published versions may differ; check
the [release notes and available assets](https://github.com/rangermix/TwitchDropsMiner/releases)
for your version. The [installation guide](https://github.com/rangermix/TwitchDropsMiner/wiki/Installation#choose-a-version) explains
how to use an unreleased source revision without mixing incompatible downloads.

## Supported use

This is a hobby project for personal use on your own hardware and home network.
Support is best-effort and limited to that setup. VPS, cloud, other third-party
hosting, and services operated for other users are outside the support scope.
Continued compatibility with Twitch is not guaranteed.

Link the correct game account to receive in-game rewards. TDM skips campaigns
reported as Not Linked by default; the [optional override](https://github.com/rangermix/TwitchDropsMiner/wiki/Using-TDM#account-link-override)
permits mining attempts without guaranteeing progress or delivery. The reward must
be available to you and earned by watching. Review your
[Twitch Drops campaigns](https://www.twitch.tv/drops/campaigns) before mining. Avoid
watching Twitch manually with the same account while the miner is running, because
simultaneous viewing can disrupt drop progress.

For bug reports, translations, and other contributions, read
[CONTRIBUTING.md](https://github.com/rangermix/TwitchDropsMiner/blob/main/CONTRIBUTING.md). Return to the
[project overview](https://github.com/rangermix/TwitchDropsMiner/blob/main/README.md) for the quick start and current contributors.
