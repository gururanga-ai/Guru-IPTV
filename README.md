# Guru IPTV

Personal IPTV app for TV (Netflix-style home, Top 10 and most-anticipated rows, sneak peeks, subtitles).

## Sign-in

- **Xtream Codes:** server address, user name, password.
- **Stalker / MAG portal:** portal address (e.g. `http://host` or `http://host/c/`), the **MAC address** (`00:1A:79:…`) in the user name box, and the serial number in the password box (optional, some portals need it). The first start takes about a minute; the full catalog then downloads in the background.

## Fire TV / Android TV (Fire OS)

Install with the **Downloader** app: enter the download link below (or its AFTVnews code) and press **Go**, then **Install**.

```
https://github.com/gururanga-ai/Guru-IPTV/releases/latest/download/Guru-IPTV-FireOS-share.apk
```

Sign in on first start with your IPTV server, user name and password.

This copy has no API keys built in. Add your own (free) keys in **⚙ Settings** to turn on the extras:

| Key | Turns on | Get it at |
|---|---|---|
| TMDB | Top 10 and "Most anticipated" rows | themoviedb.org → Settings → API |
| Wyzie Subs | Online subtitles | sub.wyzie.io |
| Groq (optional) | Genre rows ("Tamil Crime & Action" …) | console.groq.com → API Keys |

Everything else (movies, series, live TV, sneak peeks, songs and trailers) works without keys.

## Vega OS Fire TV

`Guru-IPTV-Vega.vpkg` installs only with the Vega developer tools (`vda install`), not with Downloader.
