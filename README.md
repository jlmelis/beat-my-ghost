# Beat my ghost

A one-tap climbing game where your high score is a picture, and the picture is playable.

**Play it: [beat-my-ghost.nerdyblacksmith.dev](https://beat-my-ghost.nerdyblacksmith.dev)**

Leap between two walls, dodge the spikes and saws, and last as long as you can. Then save a picture of your run and send it to a friend. When they open it in the game, they race your ghost on the same course. If they win, they send theirs back.

There are no accounts, no server and no build step. The whole game is one HTML file.

## How to play

- **Tap** (or press space) to leap to the other wall.
- **Send my ghost** makes a picture of your best run on that course.
- **Open a friend's picture** loads their ghost. A screenshot of the picture works too.

It gets faster and tighter the longer you last. The climb ends at 60 seconds, if you get there.

## The brick wall is the save file

Every picture has a purple brick wall along the bottom. Each brick is one bit: dark is 1, light is 0. Together they store the course number, the player's look and nickname, the taunt, and the timing of every leap.

Many chat apps recompress photos and strip any hidden data. The bricks are part of the visible image, so they are built to survive that, along with resizing and screenshots. The two pink ledges are how the game finds the wall, so keep both in frame if you crop.

- **The score isn't stored.** The game replays the leaps and works out the time itself, so editing the number on the picture does nothing.
- **Opening a picture never runs code.** It only reads bricks, checks them against a checksum, and replays the run.
- **Runs replay exactly.** The game moves in fixed steps, 60 per second, and each course is generated from a single number.
- **Longer runs get smaller bricks.** There are four wall sizes, and the game picks the biggest bricks that fit.

## Made to be safe to share

- Nicknames are random pairs like "Soggy Falcon", and taunts come from a fixed list. There is nowhere to type.
- Pictures are read on your own device and are not uploaded.
- Your nickname, look and best time are kept in your browser's local storage.
- The one outside request is for the Lilita One font, from Google Fonts. The game still works without it.

## Run it locally

Open `public/index.html` in a browser.

## Put it on Cloudflare

Connect this repo in the Cloudflare dashboard.

- **Workers:** leave the build command empty and use `npx wrangler deploy` as the deploy command. `wrangler.jsonc` points it at `public`. The Worker's name should match the `name` in that file.
- **Pages:** leave the build command empty and set the output directory to `public`.

## Changing the game

Everything is in `public/index.html`. The difficulty lives in `speed()` and `course()` near the top of the first script.

Changing either one changes the courses, so older pictures will no longer replay correctly. If you do, also change the version number in `packWall()` and `unpackWall()` (currently `9`), so that old pictures are turned away cleanly.

The web address appears in the page's preview tags and at the bottom of each picture. If you host your own copy, search `public/index.html` for `beat-my-ghost.nerdyblacksmith.dev`.

## License

[MIT](LICENSE)
