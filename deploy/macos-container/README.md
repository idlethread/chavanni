# macOS (Apple `container`) deployment

Runs Chavanni under Apple's `container` CLI instead of Docker, started at login by launchd.

```bash
container build -t chavanni:local .
container volume create chavanni-data && container volume create chavanni-config
container run -d --name chavanni-web --user 0:0 \
  -e TZ=Asia/Kolkata -e CHAVANNI_DATA_DIR=/data -e CHAVANNI_CONFIG_DIR=/config \
  -e CHAVANNI_HOSTNAME=localhost -e CHAVANNI_RP_ID=localhost \
  -e CHAVANNI_ORIGIN=http://localhost:8765 -e CHAVANNI_COOKIE_SECURE=0 \
  -v chavanni-data:/data -v chavanni-config:/config \
  -p 127.0.0.1:8765:8765 chavanni:local
container exec chavanni-web chavanni auth bootstrap

install -m 755 deploy/macos-container/chavanni-container-up ~/.local/bin/
sed "s#__HOME__#$HOME#g" deploy/macos-container/local.chavanni.plist > ~/Library/LaunchAgents/local.chavanni.plist
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/local.chavanni.plist
```

Notes:
- Named volumes are used because `chmod` fails on macOS bind mounts (virtiofs).
- The web container runs the scheduler jobs itself; no separate scheduler container.
- The agent supervises the container (`KeepAlive`) and runs at login only, not at bare boot.
