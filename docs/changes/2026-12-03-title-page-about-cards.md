# The About row at the foot of a title's page

The Apple TV app ends a title's page with glass cards: About, Details, Crew and Playback. The
Roku didn't have them (arc-roku#2, "Matching the Apple TV look"). They're now the last row of the
page, under Trailers & Extras, headed "About".

## What changed

- **Four cards**, each left out when it has nothing to show:
  - **About:** the title and its overview. It follows Hide Spoilers, as the overview at the top does.
  - **Details:** Released (`15 Dec 1995`, else the year), Runtime (not for a show), Content Rating,
    Genres, and Original title when it differs from the title.
  - **Crew:** Directed by, Written by (up to three names each) and Studios.
  - **Playback:** the server and profile, then the first file's quality in words
    (`4K · HDR10 · TrueHD 7.1 · Atmos`, the page's badges), bitrate (`24.1 Mbps`), size
    (`25.3 GB`), edition and file name (the name only, never its folders).
- **The look:** a light translucent rounded panel (Roku has no blur), the heading in bold, then
  each muted label with its value beside it. With the focus, the white ring and a slight zoom, as
  every other card.
- **Shared code:** the cards' contents come from `infoCards` in `src/source/shared/infocards.bs`,
  covered by `npm test`. `CardItem` draws them as a new `info` style, so the row scrolls and
  keeps its focus like the others. The size format moved into `formatSize` (`tracks.bs`), which
  the Play Version list now uses too. `scripts/make-card-art.mjs` draws the panel,
  `src/images/panel.9.png`.

## Decisions

- **Four equal cards in one row.** The Apple TV puts About full width above the other three. A
  Roku RowList gives every card in a row the same size, so About is the first of four 540 px
  cards. Three fit beside the rail and the fourth scrolls in. The alternative, a second row just
  for About, would add a step down the page.
- **Label and value on one line.** The Apple TV stacks each label over its value. Side by side,
  Playback's seven lines fit a 380 px card on a 1080p screen. A long file name wraps to a second
  line.
- **No Connection line.** The Apple TV says whether the server is on the local network. The Roku
  app doesn't know that, so Playback starts with the server and profile.
- **A light panel, not the plan's black one.** `docs/plans/apple-tv-look.md` suggested black at
  70%. That would vanish against the dark shade at the foot of the page. The Apple TV's material
  is light, so the panel is white at 14%.
- **OK on a card does nothing.** The cards are there to read, as on the Apple TV.
- **No Ratings card.** Arc's ratings are paused, as on the Apple TV.

## Checks

- `npm run check`: types fine, 358 strings, the catalogue is up to date.
- `npm test`: all passed, with new tests for the four cards:
  - their order and what's left out;
  - the release date falling back to the year;
  - a show having no runtime;
  - the original title only when it differs;
  - Playback's quality, bitrate, size, edition and file name;
  - `formatBitrate` and `formatSize`.
- `npm run build` gives `out/arc-roku.zip`.
- No simulator walk, as the owner asked; they sideload the build. To check on a Roku:
  - a film, a show and an episode, pressing Down to the About row;
  - the panel against dark and bright artwork;
  - Playback with a long file name;
  - the overview hidden with Hide Spoilers on an unwatched episode.

## Limits

- Not yet seen on a real Roku or in the simulator. Text sizes and the panel's brightness may need
  adjusting once someone has.

## Logging

Nothing new. The cards are built from the item the page already loads.
