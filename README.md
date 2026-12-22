# THREADBOUND

THREADBOUND is an original browser-based arcade prototype: guide a living constellation by steering its pulse. The flock follows the pulse's trail while you collect sparks, pass moving gates, and avoid roaming hazards.

## Controls
- Move: WASD / arrow keys
- Mouse or touch: drag/hold to steer
- Mobile: on-screen left/right buttons
- Esc: pause

## Game loop
- Collect 5 sparks to unlock the route through the gates.
- Pass every gate, then reach the far-right exit to advance.
- Hazards cost a life and reduce score.
- Each run generates a fresh field; levels add more hazards.
- Personal best and a local top-five score list are stored in the browser.

## Run locally
Open `index.html` in a modern browser. No build step is required.

## CrazyGames
The HTML5 build loads CrazyGames SDK v3 and initializes gameplay lifecycle events. Global leaderboard access is not enabled in this prototype: CrazyGames leaderboard access is invitation/configuration-gated. Browser, mobile, SDK, and platform QA remain required before submission.
