# Path recorder

An extension for **Owlbear Rodeo** that records paths and makes characters follow them automatically.

**Status: completed.** It works with the Owlbear Rodeo SDK 3.x. The project is no longer under active development: it was built for my games and it does what it was meant to do.

## What it does

- **Record a path**: from the context menu of a character token, start recording and move the token around the map; the points and their timing are saved on the token itself.
- **Manage paths**: a panel lists the recorded paths for the selected token, where you can rename them, delete them, remove single points or move a point to the token's current position.
- **Play a path**: the token follows the recorded route, with the same timing it was recorded with, and every client at the table sees the same movement.

## How it works

The extension uses `@owlbear-rodeo/sdk`. Paths are stored in the item metadata (`Path-Recorder/path`), so they travel with the token and survive a reload. Animation is applied locally on every client with `OBR.scene.local.updateItems`, while `OBR.broadcast` messages (`startAnimating`, `stopAnimating`, `joined`, `reasume`) keep the table in sync when someone joins late or the scene reloads.

## Development

```bash
npm install
npm run dev
```

Build the extension with:

```bash
npm run build
```

## Credits

Icons from [svgrepo](https://www.svgrepo.com/): mouse and recording.

## License

MIT. Started from the Owlbear Rodeo extension template.
