# Bean Rush v3 Requirements

For v3 of Bean Rush.

## Shift
- Run each shift for two minutes.
- Show the remaining time, score, and failures.
- Start or restart a shift with a clear board and zero scores.
- At time's up, show the final score and offer to play again.
- Stop gameplay at shift end and keep the final score and failure count unchanged until a new shift starts.
- Ignore drinks whose pours have not been stopped by shift end, even if they have reached minimum fill; do not award points or count additional failures for them.

## Orders
- Show up to six orders in a multi-line list.
- Add an order immediately, then every second while the list has fewer than six orders.
- Add new orders to the end of the list.
- Remove completed orders and slide remaining orders left/up to fill gaps.
- Randomize each order as a single or double of one flavor; singles use small cups and doubles use large cups.
- Offer coffee bean, chocolate, sugar, caramel, and cinnamon.
- Show each order's flavor, and quantity.

## Brewing
- Show three machines on Brew Left and three on Brew Right.
- Give each station two click areas: pour and drink.
- Each brew screen operates independently and can have one cup in add-flavor mode.
- Make a brew screen's flavor buttons available when that screen has a cup in add-flavor mode or a free machine.
- When no cup on that screen is in add-flavor mode, clicking a flavor button puts a small cup with one shot under its leftmost free machine and enters add-flavor mode.
- While a cup is in add-flavor mode, subsequent flavor presses on that screen add shots to that cup; the second shot turns it large.
- Allow additional shots and mixed flavors.
- Visually distinguish the cup in add-flavor mode.
- Make the pour button unavailable when its machine has no cup.
- Starting the machine exits add-flavor mode and enters brewing mode, allowing a new cup to be started.
- Double-tapping a drink in add-flavor mode discards it and exits add-flavor mode, allowing a new cup to be started.
- Once brewing starts, the pour control cannot stop it until the minimum fill is reached and the stop button becomes available.
- Brew small cups for 10 seconds and large cups for 20 seconds.
- Stop the pour within three seconds after the cup is ready, or the cup overflows.
- Check for a matching order only when a ready drink's pour is stopped before it overflows.
- A drink matches an order when its flavor shots match the ordered type and quantity; complete the oldest matching order.
- On success, remove the completed order, award one point, show a success toast, and automatically clear the drink to free the machine.
- If it matches no uncompleted order, automatically discard the drink.
- Count a failure when a drink overflows. Keep the machine pouring until the player discards the drink.
- Show an overflowing drink and an icon over its cup while it is overflowing.
- Make the pour button unavailable while the drink is overflowing; discarding the drink is the only action for that machine and stops it.
- During a pour, double-tap the drink to cancel the pour and discard the drink.
- Discarding a drink removes its cup and frees the machine. Count one failure per discarded drink, unless already counted for that drink.
- Double-tapping is the only interaction in the drink click area and must not interfere with other taps.
- Brewing continues while its screen is not visible; the player must visit the screen to see its status.

## Controls and feedback
- Display the version and increment it with each commit.
- Arrange three screens in order: Brew Left, Orders, Brew Right.
- Start each shift on the Orders screen.
- Swipe left to move to the next screen and right to move to the previous screen.
- Move only between adjacent screens; do not wrap between Brew Left and Brew Right.
- Provide left and right navigation buttons as bumpers on either side of each screen, including Orders.
- Swipes starting on controls must not activate those controls.
- Support mouse and touch controls.
- Activate gameplay controls on touch release, accepting small finger movements.
- Activate each tap only once without blocking rapid consecutive taps.
- Show brewing progress, completion, and failure states.
- Keep failure feedback visible for the same duration as success feedback.
- Play sounds for taps, brewing, success, failure, and shift completion.
- Fit the game to the screen and support light and dark themes.
