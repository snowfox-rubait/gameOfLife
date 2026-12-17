# Life Board — Game of Life for your GitHub profile

**Live demo:** https://gameoflife.snowfox.live/

Test Conway's Game of Life patterns on a 45×7 toroidal board shaped like a
GitHub contribution graph, then export the result as an animated SVG you can
feature in your GitHub profile README. This is the tool behind the animated
Life board on [my own profile](https://github.com/snowfox-rubait).

## What it does

- Interactive pattern tester: click cells, play/pause/step, speed control,
  random fill, clear, wrap-edges (toroidal) toggle
- Cell shade represents age, from Newborn to Veteran, in the contribution
  graph palette
- Save/load setups (export/import current board)
- Animated SVG export: pick a generation range or use the detected cycle,
  then download or copy the SVG

## Use it in your profile README

1. Open the [live demo](https://gameoflife.snowfox.live/) and design a pattern
   that survives (gliders work well on the toroidal board).
2. Generate and download the animated SVG.
3. Commit it to your profile repo (the one named after your username), e.g.
   as `assets/life.svg`.
4. Embed it in your profile `README.md`:

   ```markdown
   ![Life Board](assets/life.svg)
   ```

Note: a raw full-cycle export can be several MB (see `game-of-life.svg` in
this repo). For a profile README you may want a shorter generation range or
an optimized SVG.

## Files

- `index.html` — the whole tool, single file, no build step (also served as
  the GitHub Pages demo)
- `game-of-life.svg` — example animated SVG export (12 SE gliders,
  1260-generation cycle)
- `glider.cpp` — glider placement search used to find compatible
  12-glider configurations on the 45×7 torus

## Research notes

Glider placement results from `glider.cpp`:

```
glider shapes (4 directions x 4 phases): 16

compatible placements of a SE glider with another glider (out of 1260 per type):
  with SE: 4076 compatible placements (40 distinct column offsets, 7 row offsets)
  with NE: 4004 compatible placements (38 distinct column offsets, 7 row offsets)
  with SW: 0 compatible placements (0 distinct column offsets, 0 row offsets)
  with NW: 0 compatible placements (0 distinct column offsets, 0 row offsets)

[all gliders heading the same way (SE)] 12 gliders, verified over 1260 generations: YES
  mix: SE x12
.#.....#......#...........#..........#.......
.#......##.....##.....#......#........##....#
##.....##.....##.......##.....##.....##......
....#.................##.....##..........#...
.....#....#.#.....#..............#........##.
...###.....##......##....#.#......##.....##..
...........#......##......##.....##..........
  search finished (result is the maximum)

[right-moving mix: SE + NE (one down-right, one up-right)] 12 gliders, verified over 1260 generations: YES
  mix: NE x11 SE x1
.............................................
...###.......##.....##.....##.....##.....###.
.....#........##.....##.....##.....##......#.
....#....#...#......#......#......#.......#..
##........#......#......#......#......##.....
.#......###......##.....##.....##....#.#....#
.#..............#.#....#.#....#.#......#.....
  search hit the time limit (result is a lower bound)

[downward mix: SE + SW (one right, one left)] no valid set found

[fully opposite: SE + NW] no valid set found

[any directions] 11 gliders, verified over 1260 generations: YES
  mix: NE x10 SE x1
.........##.....##.....##...##...##.....##...
........#......#......#....#....#......#.....
............#......#................#........
....#.......##.....##...............##.....##
#....#.....#.#....#.#..............#.#......#
...###.....................................#.
........##.....##.....##...##...##.....##....
  search hit the time limit (result is a lower bound)

real	4m12.307s
user	4m29.663s
sys	0m0.022s
Shell cwd was reset to /home/claude
```

## License

MIT — see [LICENSE](LICENSE).
