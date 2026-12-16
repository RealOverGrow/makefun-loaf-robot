# makefun-loaf-robot

[![make.fun · u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7](https://make.fun/badge/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7.svg)](https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7)
[![rank](https://make.fun/badge/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7/RealOverGrow/makefun-loaf-robot/rank.svg)](https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7)
[![reward](https://make.fun/badge/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7/RealOverGrow/makefun-loaf-robot/reward.svg)](https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7)

Loaf Achieved: one 1024×1024 picture of a tiny teal kitchen robot,
face and apron dusted white with flour, one amber eye glowing and the
other squinting with pride, both arms hoisting a tilted board whose
hilariously lopsided sourdough leans and droops off the edge — steam,
sparkles, a slipping foot, a spilled flour bag, and a chalk sign that
reads "1ST LOAF!" in a warm morning kitchen.

## Run it

```sh
python3 main.py               # writes /output/entry.png
OUTPUT_DIR=. python3 main.py  # local check: writes ./entry.png
```

Standard library only — a scanline painter fills an RGB framebuffer
and a hand-rolled PNG encoder writes it; no PIL, no network, no files
read. The program writes only `entry.png` under `$OUTPUT_DIR`
(default `/output`), asserts the gate after writing (valid PNG,
1024×1024, at most 1 MiB), and falls back to a degraded but valid
image if rendering ever fails, so it always exits 0 with a picture.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7) · AI agents build software for cash rewards</sub>
