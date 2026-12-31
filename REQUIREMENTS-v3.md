# Bean Rush v3 Requirements

For v3 of Bean Rush.

The shift and gameplay rules below describe normal play. The optional practice mode has the exceptions described in How to play.

## How to play
### Requirements
- Offer optional practice from the start and completion overlays.
- Guide the player through viewing a single coffee order, navigating to a brew screen, adding a shot, starting the pour, and stopping it when Ready. Highlight the next control and allow practice to be skipped.
- Practice has no shift countdown, additional orders, penalties, or overflow. It does not carry orders, drinks, score, or failures into a real shift.
- After practice, explain exact recipe matching, double orders, discarding cups, and overflow; offer Start shift and Practice again.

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
- All gameplay timers advance only while Running: shift duration, brewing, readiness, overflow, order arrivals, and timed feedback. While Paused, preserve each timer's progress, machine states, order states and assignments, score, and failures; pause game audio.
- Resuming continues the same shift and each timer from its remaining progress, including the time until the next order arrival. Do not clear anything, add immediate or catch-up orders, or count paused time toward any gameplay timer.
- Not Started and Finished do not automatically enter Running when the game is restored.
- Entering Finished stops gameplay and freezes the score and failures until Reset or a new shift. Ignore unfinished drinks, including Ready and Overflowing drinks, without awarding points or counting additional failures.
- Shift expiry takes precedence over player actions and machine transitions occurring at the same instant.
- Machine actions, timed machine transitions, order transitions, and order arrivals occur only while Running.
- Reset clears machines and orders, zeros the score and failures, and restores the timer to two minutes without starting it. Clearing drinks and orders on Reset or a new shift does not count discards or complete orders.
- Show Start shift in an overlay before gameplay.
- At time's up, show a completion banner with the final score, failure count, and Play again control. Show score and failure counters only in this banner.
- While Paused, show a pause overlay until automatic resume.
- Keep the shared header and Reset control visible and accessible while overlays are shown.

## Screen layout
### Requirements
- Stack a shared Header, main area, and Lower Toolbar, each spanning the available width and together filling the available height, respecting device safe areas.
- Support portrait browser viewports of at least 320 x 568 CSS pixels and landscape browser viewports of at least 568 x 320 CSS pixels.
- At supported viewport sizes, fit all screens, all 12 order tickets, toolbars, and overlays without horizontal or vertical scrolling.
- Prioritize available space for machines and ingredients.

#### Header
- Use the same header on Brew Left, Orders, and Brew Right.
- Arrange three segments from left to right: Bean Rush with the version as a subtitle, Time Remaining, and Reset.

#### Brew Machine Area
- Fill the space between the header and lower toolbar with six machines in three rows of two.

#### Lower Toolbar
- Arrange Scroll Left, the active brew screen's five ingredient controls, and Scroll Right from left to right.
- Keep navigation buttons in the lower toolbar on Orders as well; show an Orders label in the middle instead of ingredient controls.

## Order board
### State Machine
One derived capacity state for the board; initially Not Full. Count both Not Started and Started orders toward capacity, including hidden Started orders.

| State | Condition | Behavior while Running |
| --- | --- | --- |
| Not Full | Fewer than 12 uncompleted orders | Add an order on the next arrival tick |
| Full | 12 uncompleted orders | Do not add orders |

### Requirements
- After the first order on shift start, arrival ticks occur approximately every second.
- Number incoming orders sequentially starting at 1 each shift. Assign a number only when an order arrives; never reuse completed order numbers.
- Show only Not Started orders in the multi-line list; hide orders as soon as they become Started.
- Show a count of all uncompleted orders out of 12, including hidden Started orders.
- Add new orders to the end of the list.
- Remove Completed orders from the order queue.
- When a discarded drink returns its order to Not Started, show that order again with its original number, in ascending order-number position.
- When all uncompleted orders are Started, show an empty-board message instead of blank ticket slots.

## Orders
### State Machine
One state machine per arriving order, with up to 12 uncompleted orders at a time; each initially Not Started.

| State | Event | Next state and effects |
| --- | --- | --- |
| Not Started | Selected under the Brewing matching rules | Started; assign the order to that drink |
| Started | Its assigned drink is discarded | Not Started; clear the assignment |
| Started | Its assigned drink completes successfully | Completed; clear the assignment |

### Requirements
- Randomize each order as a single or double of one flavor; singles use small cups and doubles use large cups.
- Offer coffee bean, chocolate, sugar, caramel, and cinnamon.
- Show each order's number and flavor. Indicate quantity with one or two ingredient icons; include the shot count in the ticket's accessible label.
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
| Adding Flavor | Pour pressed | Brewing; release the screen's flavor target and apply the matching rules below |
| Adding Flavor | Drink double-tapped | Empty; discard, count one failure, and release the flavor target |
| Brewing | Minimum fill reached | Ready |
| Brewing | Drink double-tapped | Empty; stop pouring, discard, and count one failure |
| Ready | Pour pressed and the drink has an assigned order | Empty; stop pouring, complete successfully, award one point, and show a success toast |
| Ready | Pour pressed and the drink has no assigned order | Empty; stop pouring, discard, and count one failure |
| Ready | Five-second completion window expires | Overflowing; count one failure and continue pouring |
| Ready | Drink double-tapped | Empty; stop pouring, discard, and count one failure |
| Overflowing | Drink double-tapped | Empty; stop pouring and discard without counting another failure |

### Requirements
- The pour control is available only in Adding Flavor and Ready.
- Minimum fill takes 10 seconds for a small cup and 20 seconds for a large cup.
- Ready begins at minimum fill; pouring continues through Ready and Overflowing until a transition stops it.
- Match and assign an order only when a drink enters Brewing. All flavor types and shot quantities must match exactly; choose the lowest-numbered matching Not Started order.
- If no eligible order matches, allow the drink to brew without an assignment. Do not assign orders that arrive or become available later; stopping that drink in Ready automatically discards it.
- Assignment, discard, and successful completion update the order according to the Orders state machine.
- Success and discard are transition effects, not persistent machine states; both remove the cup and free the machine.
- Feedback may remain visible after a machine becomes Empty.
- Show an icon for every added flavor beside its cup, with that flavor's shot count.
- Divide each station into two full-width, non-overlapping interaction zones: the entire upper half starts/stops pouring, and the entire lower half accepts double-taps to discard.
- Find the first free machine from top to bottom, going left to right within each row.
- Allow additional shots and mixed flavors.
- Visually distinguish the cup in Adding Flavor.
- Show the overflowing drink and an icon over its cup until the cup is cleared.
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
- Use a responsive 120 ms slide between adjacent screens. Accept rapid consecutive swipes without waiting for an earlier slide to finish; immediately retarget the slide from its current position.
- Navigate instantly when reduced motion is requested, and keep the selected screen aligned after resizing.
- Navigation does not change machine states.

## Controls and feedback
### Requirements
- Display the version and increment it with each commit.
- Swipes starting on controls must not activate those controls.
- Support mouse and touch controls.
- Activate gameplay controls on touch release, accepting small finger movements.
- Activate each tap only once without blocking rapid consecutive taps.
- Show brewing progress, completion, and failure states.
- Keep failure toasts visible for the same duration as success toasts.
- Play sounds for taps, brewing, minimum fill (a short steam hiss), success, failure, and shift completion.
- Support light and dark themes.

## Visual styling
### Requirements
- Design goal: maximize ingredient artwork size in toolbar bottles, order tickets, and cup recipes, subject to preserved proportions, surrounding padding, readable labels, and no clipping. Keep both icons visible on double orders.
- Present orders as receipt-style tickets on a cafe-themed board.
- Center double-ingredient icons together with a small gap.
- Slide visible tickets left/up when an order becomes Started.
- Show takeaway-style cups centered beneath each machine's spouts, independently of the recipe icons.
- Highlight Adding Flavor stations with a gold border and a pulsing cup glow. Use a static glow when reduced motion is requested.
- In dark mode, use thin cream outlines with a faint glow around order-ticket and cup-recipe artwork. Retain original colors without rectangular backings; keep light backgrounds on toolbar buttons.
