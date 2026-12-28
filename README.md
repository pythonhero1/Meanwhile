# Meanwhile

A concept website for made-up wedding photographers, by [Oderinde Stephen](https://oderindestephen.com). Couples miss most of their own wedding, so this studio sends two photographers: one stays with the couple, the other finds everything else.

[Live site](https://meanwhile-red.vercel.app) · [Case study and walkthrough](https://meanwhile-red.vercel.app/case-study/)

![A laughing couple under a flower arch, with a camera opening showing a guest in tears](docs/couple.jpg)

## What to try

- **See what you missed:** the shutter button flashes and opens the small picture to the whole screen.
- **The same minute, twice:** scroll, and two reels of photos move in opposite directions around a running clock.
- **Circle the keepers:** tap a photo on the film strips to ring it in red pencil. The page counts your picks.
- **How late should we stay?** The price changes and the sky moves from sun to sunset to moon.

| The day | Keepers | Prices | Phone |
| --- | --- | --- | --- |
| ![Two dances side by side with a clock reading 21:10](docs/day.jpg) | ![Film strips with two photos ringed in red](docs/keepers.jpg) | ![The latest price with a moon](docs/late.jpg) | <img src="docs/phone.jpg" alt="The opening on a phone" width="160"> |

## How it works

- Plain HTML and CSS, with no build step. The shutter, reels, clock, pencil rings and sky use no JavaScript.
- The clock is a CSS counter driven by the scroll position. Browsers without scroll timelines show the photos as two plain columns with their times.
- The date form is a demo and sends nothing.
- Checked from 320 to 1920 pixels wide, with no problems found by axe.
- Motion switches off for people who ask for less of it.

## Run it

Open `index.html` in a browser. To put it online, deploy the folder as it is, with no framework or build command.

## Credits

Photos from [Pexels](https://www.pexels.com), by other photographers. The people shown are not clients, and the captions are made up. Fonts: Bodoni Moda and Schibsted Grotesk, both under the SIL Open Font License. Meanwhile is not a real business.
