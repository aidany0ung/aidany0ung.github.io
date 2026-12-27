# Aidan Young's earlier portfolio

This repository contains Aidan Young's earlier portfolio site, served via GitHub Pages at [aidany0ung.github.io](https://aidany0ung.github.io). His current site is [aidanyoung.dev](https://aidanyoung.dev).

## Pages and demos

- [Launch page](index.html) and [portfolio home](home.html).
- [Wave Simulation](finalproject_group18/src/engine.html), a WebGL demo. Click the start button and use A and D to move the camera.
- Conway's Game of Life: [original](game_of_life/primitive.html) and variants [2](game_of_life/gol2.html), [3](game_of_life/gol3.html), [4](game_of_life/gol4.html), and [5](game_of_life/gol5.html).
- [WhaleScale Rework](whalescale/whalescale.html) and the [root-level WhaleScale page](whalescale.html), tools for measuring from uploaded images.
- [NOAA Data Tools](noaa_api.html), for tide lookups and adjusting data to Mean Lower Low Water.
- [Cytoscape test page](temp.html).

## Local preview

From the repository root, start a static server with Python 3:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in a browser. To open a specific page, append its path to that URL. No build or package install is required.

NOAA lookups and scripts loaded from CDNs need an internet connection. WhaleScale's area calculation calls `/calculate_area`, which the repository does not provide, so that feature is unavailable on the static server.
