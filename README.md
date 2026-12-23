# World of Crystal Club

A small browser game with a soundtrack. You walk through a handful of rooms, collect crystals and sounds, and at the end everything you picked up turns into a song.

**[Play it](http://crystalnights.io)**

<img src="docs/demo.gif" width="700" alt="World of Crystal Club being played: the title screen, then walking Main Street collecting crystals">

## Controls

Arrow keys or WASD to move, `Z` to talk, collect and continue.

## Run it

No build step. Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server
```

## What's in here

```
index.html   the page and the screens
js/          engine, player, rooms and interactions (plain JavaScript, canvas)
css/         styles for the rooms and crystals
EP/          the five tracks the game plays
```

## License

[MIT](LICENSE). © 2026 Brandon Nelson. Download it, change it, ship your own version.

That covers the code. The five tracks in `EP/` are my music and are not included.
