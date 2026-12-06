# LAN Party Launcher v0.49.0

## Changes

- FSO network type, Scorched Earth and Tyrian DOS titles, native OpenRCT2 Linux cart (#428 #431 #433 #435)
- Desktop chat: hover message actions, player name menu, add people (#422 #423 #424) - WIP
- Desktop layout: narrow Library/GameSpy columns, presence filter, brand block, game-frame close, TechNoir icon source (#427 #429 #432 #434 #442 #430) - WIP
- TechNoir icon: desktop app icons and web favicon from the iPhone app art (#430)
- OpenRCT2 Linux cart from the extracted AppImage, native cart preferred on Linux, FSO ini BOM/encoding, js-dos-safe eXo settings (#433 #428 #431 #435 review)
- Desktop chat: native allowlist for mutes, nicknames and invite history; final server contract (#422 #423 #424)
- Desktop chat: Messages | Channels | Games tabs and the iPhone table games on desktop (#425 #426)
- Desktop games: native allowlist for table-games routes, structured game errors and conflict refresh (#426)
- OpenRCT2 Linux cart runs usr/bin/openrct2, not a materialised AppRun copy (#433)
- Desktop chat review fixes: overlay respects mutes, stable focus, accessible alias rows, mute-load failures, newest-first roving focus (#422 #423 #424)
- Desktop games review fixes: background your-turn refresh, cached history, clearer game errors, manual tab activation (#425 #426)
- Merge build/lp832f-chess (lp832f release candidate)
- Merge build/lp832f-carts (lp832f release candidate)
- Merge build/lp832f-layout (lp832f release candidate)
- Merge build/lp832f-chatui (lp832f release candidate)
- Merge build/lp832f-chatgames (lp832f release candidate)
- Table games: check desktop client bodies against the server contract from a root test (#426)
- Desktop layout fixes from the Playwright run: compact GameSpy rows stay <= 26 px, exact column resize, game-frame border (#427 #432 #442)
- Merge build/lp832f-layout fixes into the lp832f release candidate
- FSO network ini tests create their temp game dir first (#428)
- a platform cart key only applies when that cart is installed (#433)
- Merge origin/main (R1 OpenTTD web, #449 game frame layout, iPhone build 22) into the lp832f release candidate
- add native DOSBox downloads alongside browser play
