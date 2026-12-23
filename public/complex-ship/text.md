<!-- #intro -->
**Multiplying by a number is a move.** On this screen a ship starts at the number 1. Multiply by any number and it moves to that number. Multiply again and it makes the same kind of move from where it is now.

<!-- #twice -->
On the number line, multiplying does two things. A positive number takes the ship farther out or closer in. A negative number also takes it across to the other side of 0. Cross twice and you're back where you started, so no number on the line, multiplied by itself, makes −1.

Going across is half of a full turn around 0. To do it in two equal moves, each has to be a quarter turn. The first one takes the ship from 1 to a spot straight up from 0, off the line. **That spot is called <i>i</i>, and <i>i</i> × <i>i</i> = −1** says that two quarter turns take you across.

Every spot on the screen is a number too. Go <i>a</i> along the line and <i>b</i> straight up, and you're at <i>a</i> + <i>bi</i>. These are the complex numbers.

<!-- #algebra -->
All anyone really says about <i>i</i> is that <i>i</i> × <i>i</i> = −1. Everything in this station is worked out with ordinary algebra and that one fact.

Multiply <i>a</i> + <i>bi</i> by <i>i</i> and you get −<i>b</i> + <i>ai</i>. The step along becomes a step up, and the step up becomes a step back. Both steps have made a quarter turn, so the arrow has too. That works for any <i>a</i> and <i>b</i>, so there's no spot where it fails.

<!-- #docking -->
Any number <i>w</i> is an angle and a distance: how far round it is from 1, and how far out it is from 0. Multiplying by <i>w</i> turns the ship around 0 by that angle, and multiplies how far out it is by that distance. So **the angles add and the distances multiply**.

The dock and the ship each show their angle and distance on the screen. The small arcs around 0 are the angles.

**Grid** shows the whole plane multiplied by <i>w</i> once. Everything makes the same move, pinned at 0.

When you multiply by the same <i>w</i> three times to reach a dock, you've found a cube root of the dock's number. There are always three, spread evenly around the circle.

<!-- #flying -->
The ship's heading is a number <i>h</i>, one step from 0, pointing where the nose points. Turning left multiplies <i>h</i> by one small turn, cos 3° + <i>i</i> sin 3°, sixty times a second. The ship is drawn once, with its nose at 1. To turn it, each corner is multiplied by <i>h</i>, which takes the nose to <i>h</i> and everything else along with it. Then it's moved to where the ship is. The engine pushes along <i>h</i>, and shots leave along <i>h</i>.

Write out the multiplication and it's two lines of ordinary arithmetic. For a corner (<i>x</i>, <i>y</i>) and a heading (<i>c</i>, <i>s</i>), the new corner is (<i>xc</i> − <i>ys</i>, <i>xs</i> + <i>yc</i>). Those two lines are a rotation matrix.

**Ride along** keeps the ship pointing up and turns everything else. That multiplies the world by <i>c</i> − <i>si</i>, the same turn the other way.

<!-- #controls -->
Drag the round handle, or press anywhere on the screen to bring it there. With the keyboard, <kbd>Tab</kbd> to the handle and use the arrow keys, with <kbd>Shift</kbd> for bigger steps. To fly, use the left and right arrows to turn, the up arrow for the engine, and <kbd>Space</kbd> to fire, or hold the buttons. <kbd>N</kbd> and <kbd>B</kbd> step through the stations, and <kbd>S</kbd> turns the sound off or on.

<!-- #notes -->
- **−1 has two square roots.** Two quarter turns to the right also take the ship from 1 to −1. That move is −<i>i</i>.
- **"Imaginary" is only a name.** You can't count <i>i</i> apples, but you can't count −3 apples either. You can go to the other side of 0, and you can go halfway there.
- **Undoing is multiplying too.** To undo a turn of 60° and a doubling, multiply by the number at −60° and ½ out. That's what dividing does.
- **What if you turned a tiny bit, all the time?** Then you'd go around a circle, and a number called <i>e</i> would turn up. [Exploring <i>e</i>](../exploring-e/) drives there.
- **Real programs rotate this way.** The Box2D physics engine stores the direction each body faces as a cosine and a sine, and its source says this is similar to using a complex number.

<!-- #sources -->
- Box2D, [`math_functions.h`](https://box2d.org/documentation/math__functions_8h_source.html), for `b2Rot` and `b2IntegrateRotation`.
