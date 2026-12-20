# GYMRAD — own radio server setup

## Recommended server software: AzuraCast
AzuraCast is a self-hosted radio management system. It includes station management, AutoDJ playlists, and listener stream URLs.

## Hosting plan
For five always-on stations, use an always-on VPS or dedicated server rather than your Chromebook. AzuraCast's current recommended hobby setup is around 4 CPU cores, 4 GB RAM and 40 GB disk for roughly 5–10 stations. Check the official requirements before choosing a host:
https://www.azuracast.com/docs/getting-started/requirements/

A parent/guardian should help with any paid hosting account, billing, domain registration, and legal/licensing decisions.

## Installation (Ubuntu/Debian VPS)
Use a fresh supported Linux server. Connect by SSH as an administrator, then follow the official Docker install instructions:
https://www.azuracast.com/docs/getting-started/installation/docker/

The documented installer commands are:

```bash
mkdir -p /var/azuracast
cd /var/azuracast
curl -fsSL https://raw.githubusercontent.com/AzuraCast/AzuraCast/main/docker.sh > docker.sh
chmod a+x docker.sh
./docker.sh install
```

Finish setup in the browser using the server's address. Create a strong unique administrator password and enable HTTPS for public access.

## Create five stations
In the AzuraCast admin dashboard, create these stations:

1. BEAST MODE — Power Workout
2. PHONK ZONE — Phonk / Bass
3. EDM PULSE — EDM / Electro
4. HIP-HOP POWER — Hip-Hop / Rap
5. HARDSTYLE — Hardstyle / Energy

For each station:
- Enable AutoDJ.
- Upload audio files that you own or are licensed to broadcast.
- Create a playlist and set it to play continuously / repeat.
- Configure a fallback track or playlist so the station does not go silent when its main playlist ends.
- Save the station and copy its public listener URL from the station's public page.

## Connect the five stations to the Android app
Open:
`app/src/main/java/com/gymrad/app/RadioStation.kt`

Replace `YOUR-RADIO-DOMAIN` in all five URLs with your domain, then replace each path with the exact public listener URL copied from AzuraCast. Listener URL paths can differ by station configuration, so copy them from the dashboard rather than guessing.

Do not put administrator credentials, source passwords, or private API keys in the Android app or public GitHub repository.

## Important
- The Chromebook is suitable for editing/uploading code, but it should not be the always-on public radio server.
- A VPS has recurring costs; there is no promise of free unlimited 24/7 streaming.
- You must have permission to stream every audio track. AzuraCast does not obtain music licenses for you. Check applicable Indian copyright and music-broadcast requirements before public broadcasting.
- Test each station URL in a browser or audio player before adding it to the app.
