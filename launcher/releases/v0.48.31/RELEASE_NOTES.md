# LAN Party Launcher v0.48.31

## Changes

- Split the desktop WoW item link spec into tooltip, placement and composer tests
- Keep a WoW item hover card from closing itself in very short windows
- Keep the WoW item list's own width and colours in the desktop composer
- Header icons stay transparent with a soft tint on hover, and the header gets a small music control (#407 #406)
- Review round 1 for the header music control: the header Tab order specs include it, focus lands on Play once tracks load, only playback errors read as failed, a composited equaliser, and stronger no-read and keep-playing checks (#406 #407)
- The LP button is on the desktop all the time, moves anywhere and opens its panel beside it (#405)
- Review round 1 for the desktop LP button: the key stays game-only, the button raises itself only in games or when shown, nothing covers its menu, a hidden button drops its drag, repeated monitor models keep their own place, and the settings save in turn (#405)
- Native smoke fixes for the header: Beige Box connection bars keep their quality colour on hover, and the Music button drops its native tooltip while its popover is open (#407 #406)
- Native smoke fixes for the LP button: its tooltip says click to open, drag to move and names the key as game-only, and its menu has square corners (#405)
- Pass the start time into the header music spec's browser check (#406)
