# Bean Rush v3 Requirements

For v3 of Bean Rush.

## Shift
### State Machine
One state machine for the game; initially Not Started.

| State | Event | Next state |
| --- | --- | --- |
| Not Started | Start shift | Running |
| Running | Two minutes of active play elapse | Finished |
| Running | Game tab becomes hidden, browser is backgrounded, or tab is suspended | Paused |
| Paused | Game tab is restored to the foreground and is no longer suspended | Running |
| Finished | Play again | Running |
| Any | Reset | Not Started |

### Requirements
- Starting a new shift with Start shift or Play again clears machines and orders, zeros the score and failures, opens Orders, adds the first order, and starts the two-minute timer and order arrivals.
- Pause automatically when the game tab becomes hidden, the browser is backgrounded, or the tab is suspended. Resume automatically only when the game tab is visible in the foreground and no longer suspended.
- While Paused, preserve the remaining shift time, machine states and progress, order states and assignments, score, and failures. Pause order arrival timing, timed feedback, and game audio.
- Resuming continues the same shift from its preserved state without clearing anything, adding an immediate order, or counting paused time toward any gameplay timer.
- Not Started and Finished do not automatically enter Running when the game is restored.
- Entering Finished stops gameplay and freezes the score and failures until Reset or a new shift. Ignore unfinished drinks, including Ready and Overflowing drinks, without awarding points or counting additional failures.
- Machine actions, timed machine transitions, order transitions, and order arrivals occur only while Running.
- Reset clears machines and orders, zeros the score and failures, and restores the timer to two minutes without starting it. Clearing drinks and orders on Reset or a new shift does not count discards or complete orders.
- Show the remaining time, score, and failures.
- Provide Start shift, Reset, and Play again controls.
- At time's up, show the final score and offer to play again.

## Order board
### State Machine
One derived capacity state for the board; initially Not Full. Count both Not Started and Started orders toward capacity, including hidden Started orders.

| State | Condition | Behavior while Running |
| --- | --- | --- |
| Not Full | Fewer than 12 uncompleted orders | Add an order on the next arrival tick |
| Full | 12 uncompleted orders | Do not add orders |

### Requirements
- After the first order on shift start, arrival ticks occur every second.
- After a pause, continue the remaining time until the next arrival tick; do not add catch-up orders for paused time.
- Number incoming orders sequentially starting at 1 each shift. Assign a number only when an order arrives; never reuse completed order numbers.
- Show only Not Started orders in the multi-line list; hide orders as soon as they become Started.
- Present orders as receipt-style tickets on a cafe-themed board, with a visible count of all uncompleted orders out of 12, including hidden Started orders.
- Add new orders to the end of the list.
- Remove Completed orders from the order queue.
- Slide visible tickets left/up when an order becomes Started.
- When a discarded drink returns its order to Not Started, show that order again with its original number, in ascending order-number position.
- When all uncompleted orders are Started, show an empty-board message instead of blank ticket slots.

## Orders
### State Machine
One state machine per arriving order, with up to 12 uncompleted orders at a time; each initially Not Started.

| State | Event | Next state and effects |
| --- | --- | --- |
| Not Started | A matching drink enters Brewing and this is the oldest matching Not Started order | Started; assign the order to that drink |
| Started | Its assigned drink is discarded | Not Started; clear the assignment |
| Started | Its assigned drink completes successfully | Completed; clear the assignment |

### Requirements
- Randomize each order as a single or double of one flavor; singles use small cups and doubles use large cups.
- Offer coffee bean, chocolate, sugar, caramel, and cinnamon.
- Show each order's number, flavor, and quantity.
- Assign each order to at most one drink, and each drink to at most one order.
- Started orders are unavailable for assignment to other drinks.
- An overflowing drink keeps its order Started until the drink is discarded.

## Brewing
### State Machine
One state machine per machine, 12 total; each initially Empty.

| State | Event | Next state and effects |
| --- | --- | --- |
| Empty | Flavor pressed, its screen has no flavor target, and this machine is first available | Adding Flavor; create a small cup with one shot |
| Adding Flavor | Flavor pressed on its screen | Adding Flavor; add a shot, making the cup large from the second shot onward |
| Adding Flavor | Pour pressed | Brewing; release the screen's flavor target and assign the oldest matching Not Started order, if one exists |
| Adding Flavor | Drink double-tapped | Empty; discard, count one failure, and release the flavor target |
| Brewing | Minimum fill reached | Ready |
| Brewing | Drink double-tapped | Empty; stop pouring, discard, return any assigned order to Not Started, and count one failure |
| Ready | Pour pressed and the drink has an assigned order | Empty; stop pouring, mark the assigned order Completed, award one point, and show a success toast |
| Ready | Pour pressed and the drink has no assigned order | Empty; stop pouring, discard, and count one failure |
| Ready | Three-second completion window expires | Overflowing; count one failure and continue pouring |
| Ready | Drink double-tapped | Empty; stop pouring, discard, return any assigned order to Not Started, and count one failure |
| Overflowing | Drink double-tapped | Empty; stop pouring, discard, and return any assigned order to Not Started without counting another failure |

### Requirements
- The pour control is available only in Adding Flavor and Ready.
- Minimum fill takes 10 seconds for a small cup and 20 seconds for a large cup.
- Advance brewing, readiness, and overflow timing only while the shift is Running; preserve the remaining time in each state while Paused.
- Ready begins at minimum fill; pouring continues through Ready and Overflowing until a transition stops it.
- Match and assign an order only when a drink enters Brewing. All flavor types and shot quantities must match exactly; choose the lowest-numbered matching Not Started order.
- If no eligible order matches, allow the drink to brew without an assignment. Do not assign orders that arrive or become available later; stopping that drink in Ready automatically discards it.
- Success and discard are transition effects, not persistent machine states; both remove the cup and free the machine.
- Feedback may remain visible after a machine becomes Empty.
- Show six machines on each brew screen, arranged in three rows of two.
- Show takeaway-style cups centered beneath each machine's spouts.
- Give each station two click areas: pour and drink.
- Find the first free machine from top to bottom, going left to right within each row.
- Allow additional shots and mixed flavors.
- Visually distinguish the cup in Adding Flavor.
- Show an overflowing drink and an icon over its cup while it is overflowing.
- Double-tapping is the only interaction in the drink click area and must not interfere with other taps.
- Brewing continues while another in-game screen is visible and the shift is Running; the player must visit the brew screen to see its status.

## Flavor allocation
### State Machine
One derived flavor-allocation state per brew screen, two total; each derived independently from its machines, rather than maintained as a separate lifecycle.

| Derived state | Condition | Flavor control behavior while Running |
| --- | --- | --- |
| Has Flavor Target | One machine is Adding Flavor | Available; direct flavor presses to that machine |
| No Flavor Target | No machine is Adding Flavor and a machine is Empty | Available; direct flavor presses to the first free machine |
| No Flavor Target | No machine is Adding Flavor and no machine is Empty | Unavailable |

### Requirements
- Each screen can have at most one machine in Adding Flavor.
- Interactions on one brew screen never change the other screen's flavor target.

## Navigation
### State Machine
One state machine for the visible screen.

| State | Navigate left | Navigate right |
| --- | --- | --- |
| Brew Left | No change | Orders |
| Orders | Brew Left | Brew Right |
| Brew Right | Orders | No change |

### Requirements
- Swipe right or use the left bumper to navigate left.
- Swipe left or use the right bumper to navigate right.
- Navigation does not change machine states.
- Provide wide left and right navigation bumpers on either side of each screen, extending to the bottom of the game UI.

## Controls and feedback
### Requirements
- Display the version and increment it with each commit.
- Swipes starting on controls must not activate those controls.
- Support mouse and touch controls.
- Activate gameplay controls on touch release, accepting small finger movements.
- Activate each tap only once without blocking rapid consecutive taps.
- Show brewing progress, completion, and failure states.
- Keep failure toasts visible for the same duration as success toasts; the overflowing drink and icon remain visible until the cup is cleared.
- Play sounds for taps, brewing, success, failure, and shift completion.
- Keep the game title at the top and anchor the rest of the game UI to the bottom.
- Fit every screen, including all 12 orders and controls, within the display without requiring vertical or horizontal scrolling.
- Support light and dark themes.
