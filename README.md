# Games

Two self-contained web apps, both touch-friendly, installable on an iPhone, and
fully offline once added to your Home Screen:

- **Nine Men's Morris** (`index.html`) — the classic strategy game, vs. the
  computer or pass-and-play.
- **EHP Stats Lab** (`stats.html`) — a complete interactive course in applied
  statistics: eight lessons (describing data, sampling & bias, probability
  distributions, the Central Limit Theorem, confidence intervals, hypothesis
  testing, correlation & regression, Bayesian thinking), each with an animated
  explainer (with optional spoken narration), concept notes, a hands-on lab,
  worked example, pitfalls, and a quiz — plus a final exam. Progress and quiz
  scores are saved on the device. Open `/stats.html` on the deployed site.

## Nine Men's Morris

A polished, touch-friendly **Nine Men's Morris** game that runs in the browser and
plays great on an iPhone. Play against the computer (three difficulty levels) or
pass-and-play with a friend on the same device. **Works fully offline** once added
to your Home Screen.

## Install on your iPhone (offline)

1. Open the app's URL in **Safari** on your iPhone (`/` for the game,
   `/stats.html` for the Stats Lab).
2. Tap the **Share** button → **Add to Home Screen**.
3. Launch it from the new icon — it opens fullscreen, no browser chrome, and
   **works with no internet connection** (it's cached as a Progressive Web App).
   Each app installs as its own icon.

You can also just use either app in any browser without installing.

## How to play

Nine Men's Morris is a classic strategy game for two players.

- **Placing phase:** players take turns placing their 9 pieces on empty points.
- **Moving phase:** once all pieces are placed, slide a piece to an adjacent
  empty point.
- **Mills:** line up three of your pieces along a marked line to form a *mill* —
  then remove one of your opponent's pieces (you can't take a piece that's part
  of an opponent's mill unless no other piece is available).
- **Flying:** when you're down to your last 3 pieces, you may move to *any* empty
  point, not just adjacent ones.
- **Winning:** reduce your opponent to 2 pieces, or leave them with no legal move.

Tap a highlighted point to place or move. When you form a mill, tap a flashing
opponent piece to remove it. Use **Undo** to take back a move, or **New Game** to
change opponent/difficulty.

## Files

- `index.html` — the entire game (rules, AI, and UI in one self-contained file)
- `stats.html` — the entire EHP Stats Lab (lessons, simulations, charts, fonts,
  and logo in one self-contained file — works even from `file://`)
- `sw.js` — service worker that caches both apps for offline use
- `manifest.json` / `stats-manifest.json` — PWA metadata for each app
- `icon-*.png` / `stats-icon-*.png` — app icons

## Running locally

It's just static files — open `index.html` or `stats.html` directly, or serve
the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

The service worker (offline caching) only activates when served over http(s) or
`localhost`, not from a `file://` path.
