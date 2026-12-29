# MovieNight

A home media setup that runs with Docker Compose.

## How it works

| App | What it does | Address |
|---|---|---|
| Jellyfin | Plays your movies and series | http://localhost:8096 |
| Seerr | Browse titles and request them | http://localhost:5055 |
| Radarr | Manages movies | http://localhost:7878 |
| Sonarr | Manages series | http://localhost:8989 |
| Prowlarr | Manages indexers for Radarr and Sonarr | http://localhost:9696 |
| qBittorrent | Downloads files | http://localhost:8080 |

A request goes through these steps:

1. You request a title in **Seerr**.
2. **Radarr** (movies) or **Sonarr** (series) searches the indexers from **Prowlarr**.
3. **qBittorrent** downloads it into `downloads/`.
4. Radarr or Sonarr renames it and puts it in `media/movies` or `media/shows`.
5. **Jellyfin** scans the folder and you can watch it.

Only download content you have the right to download.

## Where files and settings are stored

| What | Where | In git? |
|---|---|---|
| Movies | `media/movies` in this folder, on your computer | No |
| Series | `media/shows` in this folder, on your computer | No |
| Downloads | `downloads` in this folder, on your computer | No |
| Accounts and settings | Docker volumes named `movienight_*` | No |

The containers only *see* these folders. You can open them in File Explorer and drop your own video files in.

A clone on another computer starts empty, so repeat the installation below there.

## Installation

### 1. Start the apps

Install [Docker Desktop](https://www.docker.com/products/docker-desktop/), start it, then run this in the project folder:

```powershell
docker compose up -d
```

### 2. Jellyfin

1. Open http://localhost:8096 and follow the wizard to create your admin user.
2. Go to **Dashboard > Libraries > Add Media Library** and add:
   - **Movies**, folder `/media/movies`
   - **Shows**, folder `/media/shows`

### 3. qBittorrent

1. Find the temporary password:
   ```powershell
   docker logs qbittorrent
   ```
2. Sign in at http://localhost:8080 as `admin`.
3. Set your own password under **Tools > Options > WebUI**.

### 4. Radarr and Sonarr

Do this in both (http://localhost:7878 and http://localhost:8989):

1. Create a login: method **Forms (Login Page)**, authentication **Enabled**.
2. **Settings > Media Management > Add Root Folder**: `/movies` in Radarr, `/tv` in Sonarr.
3. **Settings > Download Clients > + > qBittorrent**: host `qbittorrent`, port `8080`, and your qBittorrent login.
4. Copy the API key from **Settings > General**.

### 5. Prowlarr

1. Open http://localhost:9696 and create a login.
2. **Settings > Apps**, add Radarr and Sonarr:

   | Field | Radarr | Sonarr |
   |---|---|---|
   | Prowlarr Server | `http://prowlarr:9696` | `http://prowlarr:9696` |
   | App server | `http://radarr:7878` | `http://sonarr:8989` |
   | API Key | from Radarr | from Sonarr |

3. Add your indexers under **Indexers**.

### 6. Seerr

1. Open http://localhost:5055 and choose **Configure Jellyfin**.
2. Sign in with:
   - **Jellyfin URL:** `jellyfin` (not `localhost`)
   - **Port:** `8096`
   - **Username and password:** your Jellyfin user
3. Click **Sync Libraries**, turn on **Movies** and **Shows**, set **External URL** to `http://localhost:8096`, save, and finish the setup.
4. Go to **Settings > Services** and add:

   | Server | Hostname | Port | API key |
   |---|---|---|---|
   | Radarr | `radarr` | `7878` | from Radarr |
   | Sonarr | `sonarr` | `8989` | from Sonarr |

   Pick a quality profile and root folder, and mark each as the default server.

Inside Docker, the apps reach each other by name (`jellyfin`, `radarr`, ...). Your browser uses `localhost`.

## Watching on a TV

Jellyfin is only reachable from this computer by default.

1. In `docker-compose.yml`, change `"127.0.0.1:8096:8096"` to `"8096:8096"`.
2. Run `docker compose up -d`.
3. Find your computer's IPv4 address with `ipconfig`.
4. In the Jellyfin app on the TV, enter `http://<that-address>:8096`.

If it does not connect, allow TCP port 8096 through Windows Firewall on private networks.

## Daily use

| Command | What it does |
|---|---|
| `docker compose up -d` | Start everything |
| `docker compose stop` | Stop everything |
| `docker compose pull` then `docker compose up -d` | Update the apps |

Accounts and settings survive restarts and updates. **`docker compose down -v` deletes them.**

## Troubleshooting

**Seerr says the volume mount was not configured properly.** Check that `docker-compose.yml` still mounts `seerr-config` at `/app/config`. If it does, remove the leftover marker file:

```powershell
docker exec seerr rm /app/config/DOCKER
docker restart seerr
```
