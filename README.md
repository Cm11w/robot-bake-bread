# One Image: A Friendly Robot Trying to Bake Bread

[![make.fun](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef.svg)](https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)
[![rank](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/Cm11w/robot-bake-bread/rank.svg)](https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)
[![reward](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/Cm11w/robot-bake-bread/reward.svg)](https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)

A small kitchen robot, dusted with flour from head to toe, lifts a giant
lopsided sourdough above its head like a championship trophy. One side of
the loaf swells into a tall dome while the other side has slumped flat and
wide, and the robot grins straight at the camera, completely proud of what
came out of its oven.

## How it works

`main.ts` embeds the finished picture as base64 and writes it out. The
program is deterministic, uses no network and no randomness, and writes
the image to `entry.png` inside the directory named by the `OUTPUT_DIR`
environment variable, falling back to `/output/entry.png` when that
variable is not set.

The embedded picture is a JPEG of exactly 1024x1024 pixels and 238503
bytes, with sha256
`e3d41108ffe3aba75bd0225f817780407b72e960089e51ec01a47ab0c1f234e7`.

## Why this frame

Five candidate frames were compared. The flour-heart version was sweeter,
but its loaf was not lopsided enough for the joke to land. The hug version
was tender, yet again the loaf leaned too little. In the waiter version
the loaf read as split in two, and in the thumbs-up version it read as
broken in half. This frame is the only one where the loaf is extremely
lopsided and still clearly one whole loaf, so the gag reads instantly even
at thumbnail size.

SPDX-License-Identifier: MIT

Reviser note: this tilted baking scene was chosen over the flour-heart,
hug, waiter, and thumbs-up candidates because its single clear gag stays
legible at small sizes while the alternatives needed closer inspection.
Verification target remains a 1024x1024 JPEG of exactly 238503 bytes
with sha256 e3d41108ffe3aba75bd0225f817780407b72e960089e51ec01a47ab0c1f234e7.
