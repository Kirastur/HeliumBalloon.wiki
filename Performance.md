I don't have a server with thousands of concurrent players, so I don't know how the plugin reacts if a lot of players having a pet at the same time.

The BallooonManager has a scheduler which checks every balloon on every server tick. This could be a problem on large servers. To overcome this, we have added the concept of a "sleeping" balloon.

As soon as the balloon stands still, the balloon goes to sleep, which means there is no movement calculation or validity check.
So a sleeping balloon consumes almost no CPU load (except micecraft's own entity handling).
The balloon wakes up if it detects a player action e.g. player move. A balloon with an oscillator (swing or rotation) associated cannot goto sleep.

We still have some more ideas for performance improvements and will implement them in a further version (e.g. oscillators with constant speed). If you need them before, please contact us.