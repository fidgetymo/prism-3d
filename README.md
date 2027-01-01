# Prism 3D

Personal fork of [Glasshouse Prism 3D](https://github.com/rorygallagher2024/glasshouse-catalog/tree/main/packages/launchers/prism-3d).

This build keeps the WebGL gallery and puts the tiles Glasshouse Home currently shows into one row:

- Inputs first, in the Inputs tab order
- Apps after that, in the Apps row order
- Hidden apps, hidden inputs, unused inputs left out by Glasshouse, hidden Apps or Inputs rows, and apps in More apps are omitted
- HDMI 2 always shows a single Plex tile, and opening it selects the Plex Box behind the receiver
- HDMI 1 shows a PC icon and HDMI 2 shows a Plex icon
- LG Home appears only when Glasshouse Home still shows that tile
- Opening the launcher lands on the last app or input Glasshouse reports
- Returning to Home wakes the gallery and accepts the arrow keys immediately, without waiting for Glasshouse's next heartbeat
- The bottom title, count, and carousel dots are hidden
- Home Assistant devices stay on the separate Home row
- Cameras on that row show as a grid of live previews. OK opens the camera full screen
- Closing the screensaver restarts those camera previews and stays on the Home tab

## Install on the TV

In Glasshouse, open Home, then Community launchers, and install:

```
https://github.com/fidgetymo/prism-3d
```

Then choose Prism 3D under Launchers.

Based on Prism 3D 1.2.0 by Glasshouse, MIT.
