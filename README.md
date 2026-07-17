# Space Nostr

A Nostr timeline visualizer set in outer space. Notes posted to a relay fly toward you as comment cards drifting out of a starfield.

## Features

- 3D starfield and card flight animation powered by Three.js
- Connects directly to a Nostr relay (`wss://yabu.me`) over WebSocket and streams kind:1 notes in real time
- Automatically fetches author profiles (kind:0) and renders the display name and avatar icon on each card
- Redraws a card's texture once its avatar image finishes loading (shows an initial-letter fallback until then)
- Single HTML file with no build step (dependencies resolved via a CDN importmap)

## Usage

Just open `index.html` in a browser. To serve it locally:

```sh
python3 -m http.server
# open http://localhost:8000
```

The connection status is shown at the bottom left of the screen.

## Configuration

Tweak the constants in `index.html`:

| Constant | Default | Description |
|---|---|---|
| `RELAY` | `wss://yabu.me` | Nostr relay to connect to |
| `SPEED` | `220` | Card flight speed (units/sec) |
| `SPAWN_Z` | `-1800` | Card spawn position (far) |
| `DESPAWN_Z` | `180` | Card despawn position (near) |

## Deploy

```sh
./update.sh
```

Uploads `index.html` to S3-compatible storage using the `aws` CLI (profile `oci`).

## Notes

- Avatar images are loaded with `crossOrigin="anonymous"`, so images from servers without CORS headers will not display and fall back to the initial letter.
- If the relay connection drops, it automatically reconnects after 3 seconds.

## License

MIT

## Author

Yasuhiro Matsumoto (a.k.a. mattn)
