# Command Center launcher

A tiny public page that gives the Bettinelli Command Center a proper phone
home-screen icon (the board itself is a Google Apps Script web app, which
can't set its own phone icon).

- `index.html`: the logo, an "Open Command Center" button, and add-to-home-screen hints. Launched from the home-screen icon, it goes straight to the board.
- `manifest.webmanifest` and `icons/`: the app name, colors and icons (from the official logo).

There is **no business data here**: just the logo and the board's link. The
board requires a company Google sign-in and the approved-people list.

Published with GitHub Pages from `main`.
