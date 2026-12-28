# Memory Game

[Play a round](https://kamel1bss.github.io/Meomry_Game/) or open [index.html](index.html) in your browser. Find six pairs of national football team badges in twelve cards.

Try clicking a third card as soon as you uncover two different badges. The third card stays face down. In [the click handler](js/index.js), `canClick` stays false for 500 milliseconds while you look at the mismatch. The timer turns both cards back over, clears the selections and lets you try again.

Matching cards stay visible. Clicking a card that’s already face up won’t score another match. After the sixth pair, accept the replay prompt to reload the page and randomize the layout.

![A matched pair of England badges and a newly revealed Germany card](docs/board.jpg)
