# script.kodi.pcproxy

PC-side Kodi Web Proxy Bridge for local development and testing of the
[Xbox Proxy Bridge](https://github.com/Dworrall21/kodiapp).

## What It Does

Connects a PC Kodi instance to the same bridge server (`127.0.0.1:8765`)
used by the Xbox proxy addon. This lets you iterate on addon changes and
test the full proxy flow without deploying to Xbox hardware.

## Installation

### From this repository (recommended during development)

1. In Kodi on your PC go to **Settings → File Manager → Add source**
2. Enter the repository URL:
   `https://dworrall21.github.io/kodi-pc-addon/`
3. Go to **Add-ons → Install from repository → Kodi PC Addon Repository → script.kodi.pcproxy**

### Manual install

Download the latest zip from
[`repo_static/script.kodi.pcproxy/`](repo_static/script.kodi.pcproxy/) and
install via **Install from zip file** in Kodi's add-on browser.

## Configuration

Default settings:

| Key | Default | Description |
|-----|---------|-------------|
| `bridge_host` | `127.0.0.1` | Bridge server address |
| `bridge_port` | `8765` | Bridge WebSocket port |
| `use_tls` | `false` | TLS not needed on localhost |
| `auth_token` | *(empty)* | Leave blank for local development |

Edit via **Add-ons → My add-ons → Services → Kodi PC Proxy → Configure**.

## Development

The addon source lives under `build_pkg/script.kodi.pcproxy/`. Rebuild the
distribution zip by running:

```bash
python3 build_pkg/script.kodi.pcproxy/build.py  # manual script if created
# or simply re-zip:
cd build_pkg/script.kodi.pcproxy && zip -r ../../repo_static/script.kodi.pcproxy/script.kodi.pcproxy-<version>.zip .
```

## Relationship to the Xbox Proxy

- This addon is **not** a replacement for the Xbox proxy.
- PC addons are developed and iterated here.
- When features are ready for Xbox, they are released via the
  [kodiapp repository](https://github.com/Dworrall21/kodiapp) and
  distributed through the main `script.xbox.proxy` repo.

## License

MIT — see [LICENSE](LICENSE).
