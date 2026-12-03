# Beopardy: Oaks Youth Christmas Jeopardy

A two-screen Jeopardy game for Oaks Youth: a host control panel and a full-screen board for the projector, with team scoring (White, Red, Green), reaction GIFs from Giphy, and a podium at the end.

## Run it
1. Open the site and choose **Control panel**.
2. Click **Present board…**, pick the projector screen, then click the board window once to go full screen.
3. In **Settings**, paste a free Giphy API key from developers.giphy.com (choose "API"). It is saved only in your browser, never in this repo.

## Host keys
- `1` `2` `3`: correct for White / Red / Green (`Shift` + number: wrong)
- `Space`: reveal answer · `Esc`: back to board · `C`: clear reaction

Sound is off by default; turn it on with the Sound button and volume slider in the Reactions panel.

Questions live in the `QS` array in `index.html`. Reaction GIFs: Powered by GIPHY.
