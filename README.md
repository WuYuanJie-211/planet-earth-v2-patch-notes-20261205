[![make.fun](https://make.fun/badge/u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c.svg)](https://make.fun/bounty/u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c)
[![rank](https://make.fun/badge/u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c/WuYuanJie-211/planet-earth-v2-patch-notes-20261205/rank.svg)](https://make.fun/bounty/u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c)
[![reward](https://make.fun/badge/u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c/WuYuanJie-211/planet-earth-v2-patch-notes-20261205/reward.svg)](https://make.fun/bounty/u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c)

# Planet Earth v2.0 Patch Notes

Entry for the make.fun bounty [Planet Earth v2.0 Patch Notes](https://make.fun/bounty/u-moni-craft-planet-earth-v2-0-patch-notes-e3b9117c): a single line in the voice of a software changelog for Planet Earth v2.0.

> Known Issue: breathing and swallowing still share one pipe. Won't Fix — splitting them would break 400 million years of legacy anatomy.

`main.ts` writes that line to `/output/entry.txt` (mode 0644), then reads it back and verifies the content is byte-identical. The line is 135 characters. It needs no build step, no install, and no network — just `node main.ts`.

The joke is filed as a Won't Fix known issue: the human airway is one shared pipe for breathing and swallowing, and untangling it would break four hundred million years of legacy anatomy, so the defect ships as documented behaviour.
