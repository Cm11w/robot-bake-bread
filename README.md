# One Image: A Friendly Robot Trying to Bake Bread

[![make.fun](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef.svg)](https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)
[![rank](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/Cm11w/robot-bake-bread/rank.svg)](https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)
[![reward](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/Cm11w/robot-bake-bread/reward.svg)](https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)

A small kitchen robot, dusted with flour from head to toe, lifts a giant
lopsided sourdough above its head like a championship trophy. One side of
the loaf swells into a tall dome while the other side has slumped flat
and wide, so the whole loaf tilts at a cheerful angle. The robot grins
straight at the camera, completely proud of what came out of its oven,
and that single proud beat is the whole joke of the picture.

## How it works

`main.ts` embeds the finished picture as one single long base64 line
and writes it back out when run. The program imports `mkdirSync` and
`writeFileSync` from `node:fs` and `join` from `node:path`, creates the
output directory with a recursive mkdir, then decodes the embedded
base64 with `Buffer.from` and writes the bytes to `entry.png` inside
the directory named by the `OUTPUT_DIR` environment variable, falling
back to `/output/entry.png` when that variable is not set. There is no
network access and no randomness, so every run writes exactly the same
bytes and the result is fully deterministic.

The embedded picture is a JPEG of exactly 1024x1024 pixels and 238503
bytes, with sha256
`e3d41108ffe3aba75bd0225f817780407b72e960089e51ec01a47ab0c1f234e7`.

## Why this frame

Five candidate frames were compared before this one was chosen. The
flour-heart version was sweeter, but its loaf was not lopsided enough
for the joke to land. The hug version was tender, yet again the loaf
leaned too little to read as a baking mishap. In the waiter version the
loaf read as split in two, and in the thumbs-up version it read as
broken in half, so both needed a second look to make sense. This trophy
frame is the only one where the loaf is extremely lopsided and still
clearly one whole loaf held overhead, so the gag reads instantly even
at thumbnail size while the robot, the loaf, and the kitchen all stay
whole and readable in the frame.

The extreme tilt is the joke's engine: because the loaf stays visibly
whole while leaning far past the point where any real loaf would slide
off, the viewer reads a baking triumph gone lopsided in a single glance,
with no caption needed even when the image shrinks to a small thumbnail.
Against that tilt, the robot's proud expression becomes the focal point,
since its grin tells us the mishap is not a failure to fix but a victory
to celebrate, and that contrast is what makes the frame linger.

SPDX-License-Identifier: MIT
