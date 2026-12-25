# unraid-icons

Icons for my own Unraid Docker containers. Unraid loads a container's icon from the **Icon URL** of its
template every time the container is installed or updated, so the picture has to be reachable without a
login. This repository is public for that reason only: it holds nothing but these pictures.

| Container | Icon URL |
| --- | --- |
| mcp-assistant | `https://raw.githubusercontent.com/HoudiMoudi/unraid-icons/main/mcp-assistant.png` |
| gymlog | `https://raw.githubusercontent.com/HoudiMoudi/unraid-icons/main/gymlog.png` |
| vikunja-ts-sidecar | `https://raw.githubusercontent.com/HoudiMoudi/unraid-icons/main/vikunja-ts-sidecar.png` |
| pgs-ocr2-worker | `https://raw.githubusercontent.com/HoudiMoudi/unraid-icons/main/pgs-ocr2-worker.png` |
| ai-subtitle-translator | `https://raw.githubusercontent.com/HoudiMoudi/unraid-icons/main/ai-subtitle-translator.png` |
| faemily | `https://raw.githubusercontent.com/HoudiMoudi/unraid-icons/main/faemily.png` |
| actual-http-api | `https://raw.githubusercontent.com/HoudiMoudi/unraid-icons/main/actual-http-api.png` |

## Adding an icon

1. Add a square PNG (256 × 256 px, transparent or solid background) named after the container, e.g. `myapp.png`.
2. In Unraid: *Docker → the container → Edit*, switch to *Advanced View*, set **Icon URL** to
   `https://raw.githubusercontent.com/HoudiMoudi/unraid-icons/main/myapp.png` and *Apply*.

Changing a picture later: Unraid caches icons under `/var/lib/docker/unraid/images/<name>-icon.png`. Delete that
file (or change the Icon URL once) and *Apply* the container again to load the new one.
