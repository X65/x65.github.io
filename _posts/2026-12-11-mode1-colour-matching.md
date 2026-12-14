---
title: Getting white right in MODE1
category: news
author: smokku
---

zbyti fixed the way the Python MODE1 converter matches a picture's colours to the X65 palette. Even pure white used to score about 9 on a lightness scale that goes up to 100.

The converter measures colour differences in Lab space to decide which palette entries to use. It was feeding that calculation a reference white 100 times too large. If you have an older conversion handy, run the same picture through with the same seed and compare the preview PNGs.

[Get the MODE1 converter](https://github.com/zbyti/x65-mode1-converter).
