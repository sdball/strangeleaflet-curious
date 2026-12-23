<!-- #intro -->
**One rule runs this whole map: go as fast as you are far.** At mile 1 you drive 1 mph. At mile 2, 2 mph. Start at mile 1, keep to the rule for an hour, and where you end up is a number called <i class="e">e</i>.

<!-- #road -->
You might guess mile 2, since you set off at 1 mph and drive for an hour. But by the time you've gone a little way the limit has gone up, so you're already going faster than 1 mph. The faster you go, the sooner the limit goes up again.

All of that settles in one place: mile 2.71828…, or <i class="e">e</i>. **<i class="e">e</i> is how far you get in one hour when your speed always matches your distance.**

Drive a second hour and you start from <i class="e">e</i> instead of 1. You're <i class="e">e</i> times as far out and going <i class="e">e</i> times as fast, so everything about the first hour happens again, <i class="e">e</i> times bigger. Each hour multiplies your mile by <i class="e">e</i>. After <i>t</i> hours you're at mile <i class="e">e</i><sup><i>t</i></sup>.

<!-- #signs -->
Nobody can watch every sign. So look only now and then: read the limit, and hold that speed until the next look. The blue car updates its speed continuously and reaches mile <i class="e">e</i>. You're in the red one.

Look once and you do 1 mph all hour, to mile 2. Look twice and the second half hour starts from mile 1.5, at 1.5 mph, so you reach 2.25. Each time, you cover a bit more, because each stretch starts farther out than the last.

With <i>n</i> looks, each one lasts 1/<i>n</i> of an hour, so it carries you 1/<i>n</i> as far again as you've already come. That multiplies your mile by 1 + 1/<i>n</i>. Do it <i>n</i> times and you're at mile (1 + 1/<i>n</i>)<sup><i>n</i></sup>.

More looks get you farther, but by less each time, and they never get you past <i class="e">e</i>. You're always a little behind the limit, and the blue car never is. **<i class="e">e</i> is where you end up as you look more and more often.**

<!-- #pond -->
The duckweed in this pond makes more duckweed: one new plant a day for every plant there is. So more duckweed means faster growth, and twice as much duckweed grows twice as fast. 100 plants grow at 100 plants a day.

You might expect 200 tomorrow. But the new plants start making plants too, so the growth speeds up all day, just as the speed limit went up while you drove. After a day there are 100 × <i class="e">e</i>, about 272.

It's the road's rule with plants in place of miles and days in place of hours: **the growth always matches the population**. Start with a different number of plants and you still multiply by <i class="e">e</i>.

**<i class="e">e</i> is how much a population multiplies in one day when its growth always matches its size.** The same goes for anything that grows in proportion to how much there is, like money earning interest.

<!-- #robot -->
On the road the car always pointed away from home. The robot can point anywhere, but its rule for speed is the same: as many miles an hour as it is miles from home. On the map, the two arrows are always the same length.

Before it leaves, you set the angle between those arrows. The robot keeps its blue dish on home and holds that angle the whole way, so it turns as it goes. The angle can't change during the trip. Pick a new one and it starts a new trip from mile 1.

Set it sideways, at right angles to the line from home, and it gets no closer and no farther. It stays 1 mile out, so it stays at 1 mph, and it goes in a circle. The circle is 2π miles around, so halfway takes π hours and puts it straight across home, at mile −1.

That's what <i class="e">e</i><sup><i>i</i>π</sup> = −1 says. <i class="e">e</i> is the rule, <i>i</i> is the quarter turn you set, and π is how many hours the robot drove. [Complex Numbers](../complex-numbers/) shows why a quarter turn is called <i>i</i>.

<!-- #controls -->
Press **Drive**, **Grow**, or **Go**, or drag the slider to move through time yourself. On the road, drag the flag. For the robot, turn the dial, or drag anywhere on the map to point it there. With the keyboard, <kbd>Tab</kbd> to the dial and use the arrow keys, with <kbd>Shift</kbd> for bigger steps. <kbd>N</kbd> and <kbd>B</kbd> step through the stations.

<!-- #notes -->
- **The units don't matter.** Start at kilometer 1, read the signs in kilometers an hour, and after an hour you're at kilometer <i class="e">e</i>. All that matters is that speed and distance are the same number.
- **Doubling takes 0.693 hours, from anywhere.** Mile 1 to mile 2 takes as long as mile 10 to mile 20, because at mile 10 you're going ten times as fast. That 0.693 is the natural logarithm of 2: how long the road takes to reach mile 2. [Logarithms](../logarithms/) has more.
- **A bank asked this first.** Put in $1 at 100% interest a year. Paid once, it's $2 at the end of the year. Paid in two halves it's $2.25, because the first half's interest earns interest too. Those are the first two drives past the signs. Jacob Bernoulli worked on what happens when it's paid every instant, and showed in 1690 that the total stays between 2 and 3.
- **Point home and you never get there.** The closer you are, the slower you go. Every 0.693 hours halves what's left. A cup of tea cools toward room temperature the same way.
- **This pond is in a hurry.** At this rate the duckweed doubles in 0.693 days, about 17 hours. The fastest duckweeds measured in a lab took a little over a day. Real ponds also run out of room, and then the growth slows down.

<!-- #sources -->
- Jacob Bernoulli, "Quaestiones nonnullae de usuris, cum solutione problematis de sorte alearum," <i>Acta Eruditorum</i> (May 1690), pp. 219–223.
- P. Ziegler, K. Adelmann, S. Zimmer, C. Schmidt, and K.-J. Appenroth, "Relative in vitro growth rates of duckweeds (Lemnaceae): the most rapidly growing higher plants," <i>Plant Biology</i> 17, supplement 1 (2015), pp. 33–41.
