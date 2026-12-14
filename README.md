# CSS Mario Clouds

A pure-CSS homage to Cory Arcangel's *Super Mario Clouds* (2002), the artist's hacked
Super Mario Bros. cartridge with everything erased except the sky and its slowly scrolling
clouds.

This version rebuilds that sky in the browser with no JavaScript: pixel-art clouds drift
right to left across a bright blue sky, row after row, on endless staggered loops.
It fills any window and runs forever.

**See it:** [modes.io/mario-clouds](https://modes.io/mario-clouds/)
or [wmodes.github.io/clouds](https://wmodes.github.io/clouds/).

## How it is built

- `index.html` lays out eight rows of clouds, each with two single clouds and one triple cloud.
- `css/index.css` does all the motion: every cloud runs the same linear `goLeft` keyframe
  animation, and a staggered `animation-delay` per cloud keeps the sky from repeating in step.
  The delays are CSS custom properties (`--delay0` to `--delay23`); a comment in the
  stylesheet records the small Python routine that spread them across the cycle.
  `--totalCycleTime` sets how slowly the clouds travel.
- `images/` holds the two cloud sprites as PNGs, with their Illustrator sources (`.ai`).

There is no build step: open `index.html` or serve the folder.

## Where it is published

This repo is a piece on the [modes.io interactive shelf](https://github.com/wmodes/interactive),
served at `https://modes.io/interactive/clouds/` and shown in its portfolio post. The shelf pins
a release tag of this repo; to publish a change, tag a new release here and move the shelf to it.

It began as an experiment in [webexperiments](https://github.com/wmodes/webexperiments).

## License

[MIT](LICENSE). *Super Mario Clouds* is Cory Arcangel's work; Super Mario Bros. and its
artwork belong to Nintendo.
