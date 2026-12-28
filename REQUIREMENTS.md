# Bean Rush Requirements

Applies to `bean-rush.html`.

## Shift
- Run each shift for two minutes.
- Show the remaining time, score, and failures.
- Start or restart a shift with a clear board and zero scores.
- At time's up, show the final score and offer to play again.

## Orders
- Show up to six orders and matching brewing stations.
- Add an order immediately, then every second when a station is free.
- Randomize each order's flavor, size, and single or double quantity.
- Offer no flavor, chocolate, sugar, caramel, vanilla, and cinnamon.
- Show each order's flavor, quantity, and cup size.

## Brewing
- Give each station two click areas: pour and drink.
- Select one drink at a time to add flavor.
- Mark the drink wrong immediately for an incorrect or excess flavor.
- Mark the drink wrong if pouring starts before its flavors are correct.
- Count a wrong drink as one failure and show a trash icon over its cup.
- Allow wrong drinks to continue brewing while showing the trash icon.
- Start, pause, and resume brewing with the station button.
- Brew small cups for 10 seconds and large cups for 20 seconds.
- Finish within three seconds after the cup is ready.
- Award one point when the brew and flavor match the order.
- Automatically reset overbrewed drinks; count a failure only if not already counted.
- Stop and reset discarded drinks without counting another failure.

## Controls and feedback
- Display the version and increment it with each commit.
- Tap the Orders/Brew toggle to switch views; keep the selected view visible until switched again.
- Label the toggle with the view it will open: Orders or Brew.
- Do not switch views by swiping; arrow keys still switch views.
- Support mouse, touch, and keyboard controls.
- Activate gameplay controls on touch release, accepting small finger movements.
- Activate each tap only once without blocking rapid consecutive taps.
- Show brewing progress, selection, completion, and failure states.
- Play sounds for taps, brewing, success, failure, and shift completion.
- Fit the game to the screen and support light and dark themes.
