# Fantasy Cricket

A browser-only fantasy cricket team builder in plain HTML, CSS and JavaScript (2023). Enter two
team names, toss a coin to decide who bats first, then pick an XI for each side from a pool of
international players within a credit budget, and name a captain and vice-captain.

## Team rules

The page enforces these while you pick:

- 11 players per team
- at most 5 batsmen and at most 5 bowlers
- exactly one wicketkeeper
- a budget of 100 credits; every player has a credit value
- no player picked twice
- a captain and a vice-captain must be chosen before moving on to the second team

## Run it

No build step or dependencies. Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

`index.js` holds all the logic and the player list (`playersData`), and `style.css` the styles.
