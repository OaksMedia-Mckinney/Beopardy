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

Edit questions, points and board size in the control panel's **Edit board** tab. Boards can be saved in the browser or exported/imported as `.json` files.

Use **Screen layout** in the control panel to move the board content inward on wide projector screens. Reaction GIFs: Powered by GIPHY.

## ProPresenter
In the control panel, copy the link from **Link a screen in ProPresenter**. In ProPresenter's slide editor, add a Web (HTML) object, paste the link, and size it to the slide. The board follows the control panel live (uses PeerJS's free public relay, so both need internet).
