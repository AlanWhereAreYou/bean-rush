# Bean Rush v3 Requirements

For v3 of Bean Rush.

## Shift
### State Machine
One state machine for the game; initially Not Started.

| State | Event | Next state |
| --- | --- | --- |
| Not Started | Start shift | Running |
| Running | Two minutes elapse | Finished |
| Finished | Play again | Running |
| Any | Reset | Not Started |

### Requirements
- Entering Running clears machines and orders, zeros the score and failures, opens Orders, adds the first order, and starts the two-minute timer and order arrivals.
- Entering Finished stops gameplay and freezes the score and failures until Reset or a new shift. Ignore unfinished drinks, including Ready and Overflowing drinks, without awarding points or counting additional failures.
- Machine actions, timed machine transitions, and order arrivals occur only while Running.
- Reset clears machines and orders, zeros the score and failures, and restores the timer to two minutes without starting it. Clearing drinks and orders on Reset or a new shift does not count discards or complete orders.
- Show the remaining time, score, and failures.
- Provide Start shift, Reset, and Play again controls.
- At time's up, show the final score and offer to play again.

## Orders
### State Machine
One lifecycle per arriving order, with up to 12 Pending orders at a time; one derived capacity state for the board.

Each arriving order enters Pending. Completion is the transition effect defined by the machine's successful stop, not a persistent order on the board.

Board capacity is derived from the number of Pending orders:

| State | Condition | Behavior while Running |
| --- | --- | --- |
| Has Room | Fewer than 12 Pending orders | Add an order on the next arrival tick |
| Full | 12 Pending orders | Do not add orders |

### Requirements
- After the first order on shift start, arrival ticks occur every second.
- Number incoming orders sequentially starting at 1 each shift. Assign a number only when an order arrives; never reuse completed order numbers.
- Show pending orders in a multi-line list.
- Add new orders to the end of the list.
- Slide remaining orders left/up to fill gaps when an order is removed.
- Randomize each order as a single or double of one flavor; singles use small cups and doubles use large cups.
- Offer coffee bean, chocolate, sugar, caramel, and cinnamon.
- Show each order's number, flavor, and quantity.

## Brewing
### State Machine
One state machine per machine, 12 total; each initially Empty.

| State | Event | Next state and effects |
| --- | --- | --- |
| Empty | Flavor pressed, its screen has no flavor target, and this machine is first available | Adding Flavor; create a small cup with one shot |
| Adding Flavor | Flavor pressed on its screen | Adding Flavor; add a shot, making the cup large from the second shot onward |
| Adding Flavor | Pour pressed | Brewing; release the screen's flavor target |
| Adding Flavor | Drink double-tapped | Empty; discard, count one failure, and release the flavor target |
| Brewing | Minimum fill reached | Ready |
| Brewing | Drink double-tapped | Empty; stop pouring, discard, and count one failure |
| Ready | Pour pressed and an order matches | Empty; stop pouring, complete and remove the oldest matching Pending order, award one point, and show a success toast |
| Ready | Pour pressed and no order matches | Empty; stop pouring, discard, and count one failure |
| Ready | Three-second completion window expires | Overflowing; count one failure and continue pouring |
| Ready | Drink double-tapped | Empty; stop pouring, discard, and count one failure |
| Overflowing | Drink double-tapped | Empty; stop pouring and discard without counting another failure |

### Requirements
- The pour control is available only in Adding Flavor and Ready.
- Minimum fill takes 10 seconds for a small cup and 20 seconds for a large cup.
- Ready begins at minimum fill; pouring continues through Ready and Overflowing until a transition stops it.
- Check for a matching Pending order only when the pour control is pressed in Ready. All flavor types and shot quantities must match exactly.
- Success and discard are transition effects, not persistent machine states; both remove the cup and free the machine.
- Feedback may remain visible after a machine becomes Empty.
- Show six machines on each brew screen, arranged in three rows of two.
- Give each station two click areas: pour and drink.
- Find the first free machine from top to bottom, going left to right within each row.
- Allow additional shots and mixed flavors.
- Visually distinguish the cup in Adding Flavor.
- Show an overflowing drink and an icon over its cup while it is overflowing.
- Double-tapping is the only interaction in the drink click area and must not interfere with other taps.
- Brewing continues while its screen is not visible; the player must visit the screen to see its status.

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
