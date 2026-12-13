# Torsdags Pingis – Cast receiver

Google Cast Custom Web Receiver (16:9 TV scoreboard) for the Torsdags Pingis Android app.

- Receiver URL: `https://patpendoooo.github.io/torsdags-pingis-cast/receiver.html`
- Custom namespace: `urn:x-cast:se.torsdagspingis.scoreboard` (JSON)
- Look matches app v1.14+: falcon "Torsdags Pingis" banner, Falcon Export cans, serving dots, green serve arrow, dark navy falcon "WINNER" card.
- Self-contained: fonts, banner, winner emblem and can images are inlined in `receiver.html`. The only external file is the official Cast receiver SDK from gstatic (loaded only on a real Cast device, not in `?demo` mode).

## Message schema (sender → receiver)

```json
{ "type": "state", "v": 1,
  "state": { "names": ["Svensson", "Gustavsson"], "scores": [7, 4], "penalties": [0, 0],
             "firstServer": 0, "leftPlayer": 0, "status": "playing" } }
```

`status` is `setup` | `playing` | `finished`. Player ids are 0/1. A bare state object (without the wrapper) or a JSON string is also accepted.

## Browser testing

- `receiver.html?demo=1` cycles through all states every 4 s.
- `receiver.html?demo=setup|playing|penalty|matchpoint|deuce|finished` shows one state.
- `window.__setDemoState(message)` applies a message exactly as the app sends it.
