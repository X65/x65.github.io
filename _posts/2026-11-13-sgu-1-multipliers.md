---
title: SGU-1 gets all fifteen multipliers
category: news
author: smokku
---

Each SGU-1 FM operator now gets the full set of Yamaha OPM/OPN pitch
multipliers.

The old OPL table gave some settings the same pitch. A patch with
`MUL=11`, for example, played the operator at ten times the base pitch.
In ratio mode, `1` through `15` now give their own ratios, and `0` still
means half speed. To keep the sound of an OPL patch when bringing it over
by hand, translate `11 → 10`, `13 → 12` and `14 → 15`. SGU Tracker does
that for its OPL imports.

Reset clears feedback and waveform history, so a fresh attack starts the
same way each time. The filter can recover after extreme settings without
changing the ordinary cutoff response.

Try **K0mar** and **Supremacy**, two example tracker songs in the
[SGU-1 repository](https://github.com/X65/SGU-1).
