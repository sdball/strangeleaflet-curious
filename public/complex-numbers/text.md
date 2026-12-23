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

Fill in the blanks and press **Go**. The ship turns first and then stretches, so you can see each part. Doing them the other way round would end in the same place. Every try leaves from the start, and the trails of your earlier tries stay on the screen.

Written as <i>a</i> + <i>bi</i>, the same number says how far along and how far up it is. To get from there to the angle and distance, find that spot on the screen and look at it from 0.

**Grid** lays a pink grid over the screen that moves with the ship. Multiplying moves every number on the plane the same way, all pinned at 0, and the ship is only one of them.

When you multiply by the same <i>w</i> three times, you're looking for a cube root. There are always three, spread evenly around the circle.

<!-- #flying -->
The ship's heading is a number <i>h</i>, one step from 0, pointing where the nose points. Turning left multiplies <i>h</i> by one small turn, cos 3° + <i>i</i> sin 3°, sixty times a second. The ship is drawn once, with its nose at 1. To turn it, each corner is multiplied by <i>h</i>, which takes the nose to <i>h</i> and everything else along with it. Then it's moved to where the ship is. The engine pushes along <i>h</i>, and shots leave along <i>h</i>.

Write out the multiplication and it's two lines of ordinary arithmetic. For a corner (<i>x</i>, <i>y</i>) and a heading (<i>c</i>, <i>s</i>), the new corner is (<i>xc</i> − <i>ys</i>, <i>xs</i> + <i>yc</i>). Those two lines are a rotation matrix.

**Ride along** keeps the ship pointing up and turns everything else. That multiplies the world by <i>c</i> − <i>si</i>, the same turn the other way.

<!-- #controls -->
Drag the round handle, or press anywhere on the screen to bring it there. With the keyboard, <kbd>Tab</kbd> to the handle and use the arrow keys, with <kbd>Shift</kbd> for bigger steps. In Docking, type in a blank or use its − and + buttons, or the up and down arrow keys, and press <kbd>Enter</kbd> to go. To fly, use the left and right arrows to turn, the up arrow for the engine, and <kbd>Space</kbd> to fire, or hold the buttons. <kbd>N</kbd> and <kbd>B</kbd> step through the stations, and <kbd>S</kbd> turns the sound off or on.

<!-- #notes -->
- **−1 has two square roots.** Two quarter turns to the right also take the ship from 1 to −1. That move is −<i>i</i>. It's the same on the number line, where 4 has two square roots, 2 and −2. The two square roots of a number are always straight across 0 from each other.
- **"Imaginary" is only a name.** You can't count <i>i</i> apples, but you can't count −3 apples either. You can go to the other side of 0, and you can go halfway there.
- **Undoing is multiplying too.** To undo a turn of 60° and a doubling, multiply by the number at −60° and ½ out. That's what dividing does.
- **Turns stack by multiplying.** One small turn in Flying is 3°, so holding left for 120 of them brings the ship all the way round. That's (cos 3° + <i>i</i> sin 3°)<sup>120</sup> = 1. Those 120 headings are spread evenly around the circle, the way a dock reached in three has three answers.
- **Turning the world turns it the other way.** Ride along keeps the ship still, so everything else has to turn right when you steer left. Its number is cos <i>θ</i> − <i>i</i> sin <i>θ</i>, and its matrix has the minus sign on the other sine.
- **The matrix is the multiplication written out.** Multiply (<i>x</i> + <i>yi</i>)(<i>c</i> + <i>si</i>) and the part along is <i>cx</i> − <i>sy</i>, and the part up is <i>sx</i> + <i>cy</i>. Those are the two rows of a rotation matrix. Its four numbers are only <i>c</i> and <i>s</i>, each written twice.
- **Real programs rotate this way.** The Box2D physics engine stores the direction each body faces as a cosine and a sine, and its source says this is similar to using a complex number. There's no angle to wrap past 360°.
- **A tiny turn hardly needs a sine.** To turn a body by a small angle <i>ε</i>, Box2D multiplies by 1 + <i>εi</i>: stay where you are, and step sideways by <i>ε</i> of your distance from 0. That's almost a pure turn, by <i>ε</i> in radians. It then scales the result back to length 1 to take out the small stretch.
- **What if you turned a tiny bit, all the time?** Split a turn of <i>θ</i> into more and more of those sideways steps and you end up on the circle, at cos <i>θ</i> + <i>i</i> sin <i>θ</i>. That spot is also called <i>e</i><sup><i>iθ</i></sup>. [Exploring <i>e</i>](../exploring-e/) shows where the <i>e</i> comes from.

<!-- #history -->
- **Useful before they made sense.** In 1572 Rafael Bombelli's <i>L'Algebra</i> gave rules for calculating with square roots of negative numbers. The formula for solving cubic equations sometimes passed through them on its way to a perfectly ordinary answer, so he worked with them without saying what they were.
- **"Imaginary" was a put-down.** René Descartes called such roots imaginary in <i>La Géométrie</i> in 1637. He meant that you could imagine them, but no actual quantity matched them. The name stuck.
- **A surveyor drew the picture.** Caspar Wessel, a surveyor working on the map of Denmark, presented numbers as arrows on a plane to the Royal Danish Academy in 1797, with multiplication as adding angles and multiplying lengths. His paper was published in Danish in 1799 and went almost unread for a century, until it was rediscovered in 1895 and translated into French in 1897. Jean-Robert Argand found the same picture on his own and published it anonymously in 1806, which is why it's often called the Argand diagram. Carl Friedrich Gauss had been using it privately, and in 1831 he backed it in print and gave the numbers their name: complex.
- **Euler's formula** appeared in Leonhard Euler's <i>Introductio in analysin infinitorum</i> in 1748, decades before anyone drew the plane. He reached it with algebra, not pictures: take a tiny angle, use it an infinitely large number of times, and see what the powers settle on. [Exploring <i>e</i>](../exploring-e/) sends a robot along the same path.
- **There's no three-part version.** William Rowan Hamilton spent years looking for numbers with three parts that would do for 3D rotation what complex numbers do in 2D. He later wrote to his son that every morning at breakfast the boys asked, "Well, Papa, can you multiply triplets?" and he'd shake his head. On 16 October 1843, walking beside the Royal Canal in Dublin, he saw that it took four parts, not three, and scratched <i>i</i>² = <i>j</i>² = <i>k</i>² = <i>ijk</i> = −1 into Broom Bridge. His quaternions now turn spacecraft, phones, and game cameras. Ken Shoemake brought them to computer animation in 1985.

<!-- #sources -->
- Rafael Bombelli, <i>L'Algebra</i> (Bologna, 1572).
- René Descartes, <i>La Géométrie</i> (1637), an appendix to the <i>Discourse on Method</i>.
- Caspar Wessel, "Om Directionens analytiske Betegning," <i>Nye Samling af det Kongelige Danske Videnskabernes Selskabs Skrifter</i> (1799); French translation by H. G. Zeuthen, <i>Essai sur la représentation analytique de la direction</i> (Copenhagen, 1897); English translation by Flemming Damhus, <i>On the Analytical Representation of Direction</i>, ed. Bodil Branner and Jesper Lützen (Royal Danish Academy, 1999).
- Jean-Robert Argand, <i>Essai sur une manière de représenter les quantités imaginaires dans les constructions géométriques</i> (Paris, 1806), published anonymously.
- Leonhard Euler, <i>Introductio in analysin infinitorum</i>, volume 1, chapter 8 (Lausanne, 1748).
- Carl Friedrich Gauss, "Theoria residuorum biquadraticorum, commentatio secunda" (presented 1831, printed 1832), and his notice of it in the <i>Göttingische gelehrte Anzeigen</i> (23 April 1831).
- William Rowan Hamilton, letter to his son Archibald (1865), recalling the walk to Broom Bridge.
- Ken Shoemake, "Animating Rotation with Quaternion Curves," <i>SIGGRAPH '85</i>.
- Box2D, <a href="https://box2d.org/documentation/math__functions_8h_source.html"><code>math_functions.h</code></a>, for <code>b2Rot</code> and <code>b2IntegrateRotation</code>.
- Paul J. Nahin, <i>An Imaginary Tale: The Story of √−1</i> (Princeton University Press, 1998).
