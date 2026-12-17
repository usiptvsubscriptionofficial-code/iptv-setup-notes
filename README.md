# IPTV setup notes

Plain-language notes on how an IPTV player connects to a service, and what to check when something does not load. Maintained by [US IPTV Subscription](https://usiptvsubscription.com/).

There are three common ways to connect: an **Xtream Codes login**, an **M3U playlist** and a **MAC / portal** link. The TV guide (EPG) is a separate piece in the first two.

## Xtream Codes login

- You get three values: a server URL, a username and a password.
- Most current player apps accept it, including TiviMate, IBO Player Pro and Hot Player.
- The player loads live channels, movies, series and the TV guide in one step, and links the guide to the channels for you.
- Username and password are case-sensitive. Most "login failed" errors are a typo or a space copied at the end.

## M3U playlist

- You get one long URL. It often ends in `.m3u` or `.m3u8`, or looks like `get.php?...&type=m3u_plus`.
- An M3U file is plain text. Each channel is an `#EXTINF` line (name and attributes) followed by the stream URL.
- `m3u_plus` playlists add attributes such as `tvg-id`, `tvg-logo` and `group-title`.
- The `tvg-id` is what connects a channel to its guide entry.
- The guide is not inside the playlist: add the EPG URL separately in the player.

```
#EXTM3U
#EXTINF:-1 tvg-id="news.example" tvg-logo="https://example.com/logo.png" group-title="News",Example News
http://server.example:8080/live/user/pass/1234.ts
```

## EPG (TV guide)

- EPG data usually comes as an XMLTV file: an `xmltv.php` link or a `.xml` / `.xml.gz` file.
- Each `<programme>` entry has a `channel` attribute. It must match the channel's `tvg-id`, or the guide stays empty for that channel.
- XMLTV times carry a time zone offset, for example `20261217200000 +0000`. If the whole guide is shifted by a few hours, check the player's EPG time offset setting first.
- Most players refresh the guide on a schedule. After adding a new EPG URL, start a manual refresh.

## MAC / portal

- Some players, often on smart TVs, show a device MAC address on their first screen.
- The service links that MAC address to the account, and the player loads the channels from the portal.
- The connection is tied to that one device. A new TV or a reinstalled app can show a different MAC address.

## Quick troubleshooting

1. **Guide is empty:** refresh the EPG in the player, then check that `tvg-id` and the XMLTV `channel` values match.
2. **Login error:** retype the username and password by hand instead of pasting them.
3. **One channel buffers:** try a few other channels. If they all buffer, run a speed test on the TV itself, not on a phone.
4. **App will not install on Fire TV:** check the model. Fire OS models (Fire TV Stick 4K Plus, 4K Max) can install apps with Downloader. Vega OS models install apps from the Amazon Appstore only.

## More guides

Step-by-step setup guides for Fire TV, Roku, Android TV and smart TVs are on **[US IPTV Subscription](https://usiptvsubscription.com/)**.
