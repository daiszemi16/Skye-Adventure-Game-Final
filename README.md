# Skye Adventure

![version](https://img.shields.io/badge/version-1.0.2-blue)

Skye Adventure is a Flappy Bird-style arcade game. Guide your bird through the pipes, collect coins, and see how far you can fly. It is playable in the browser (Vite + Canvas) and also ships with the original Python/Pygame version.

## Play now :grinning:

[https://skye-adventure-game-very-final.vercel.app](https://skye-adventure-game-very-final.vercel.app)

## Gameplay

Fly through the gaps between the pipes to score points. Timing is everything: flap too early or too late and you crash into a pipe or the ground, and the game ends.

- Each pipe you pass gives **+1 score**.
- Grab the **coins** to build up your coin count.
- Choose your bird with the **◀ ▶** arrows on the start screen.
- The sky changes at **11**, **21** and **31** points.

![screen record](gaming.gif)

## Controls

| Action | Keyboard | Touch / Mouse |
| --- | --- | --- |
| Flap | `Space` | Tap / click |
| Restart after game over | `Esc` | Click **Retry** |

## Run it locally

### Web version

```bash
npm install
npm run dev        # http://localhost:5173
```

Edit anything in `src/` (game code, `style.css`) and the preview updates instantly.

| Command | What it does |
| --- | --- |
| `npm run dev` | Dev server with hot reload (port 5173) |
| `npm run build` | Production build into `dist/` |
| `npm run preview` | Serve the production build locally (port 4173) |
| `npm run play:python` | Run the Pygame version |

### Python (Pygame) version

1. Install Python 3 and the dependencies: `pip install -r requirements.txt`
2. Start the game: `python3 main.py`
3. Press `Space` to flap, and `Esc` to restart after a crash.

## Deploy to Vercel

Push the repo to GitHub and import it at [vercel.com/new](https://vercel.com/new), or run `npx vercel`. The `vercel.json` file already sets the Vite preset, the build command (`npm run build`) and the output directory (`dist`). Leave the Root Directory blank, since `index.html` sits at the top level of the repo.

## Contributing

Suggestions, bug fixes and new features are welcome. Feel free to open a pull request.

## License

Licensed under the Apache License 2.0. See the `LICENSE` file for details.
