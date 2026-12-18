<!-- #intro -->
Grow 1 by all of itself and you get 2. Grow it in smaller and smaller pieces, each building on the last, and you get a little more every time, but never more than 2.71828…. That number is <span class="v">e</span>. Start on the number line, where <span class="v">e</span> and its powers come from, then push sideways into the plane of [complex numbers](/complex-numbers/), where the same recipe walks around a circle. {.lede}

Pick a station from the row along the top, or press <kbd>N</kbd> and <kbd>B</kbd> to step through them. The <b>i</b> button beside each station's name, or <kbd>I</kbd>, explains it. Slide the controls in the tray beside each board. In Station 4, drag <span class="v">z</span>, or press anywhere on the board to bring it there. You can also reach it with <kbd>Tab</kbd> and nudge it with the arrow keys. Hold <kbd>Shift</kbd> for bigger steps. {.howto}

<!-- #station-1 -->
Start at 1 and grow it by all of itself in one step: you land on 2. Now split that growth into <span class="v">n</span> pieces. Each piece multiplies by 1 + 1/<span class="v">n</span>, so it adds 1/<span class="v">n</span> of whatever you have **now**, including what the earlier pieces added. That growth on growth lands you a little further every time you split it finer.

Every landing leaves a mark. Zoom in as the marks bunch up: they crowd toward 2.71828…, but never get past it. **That number is <span class="v">e</span>.** Station 2 shows what it means.

<!-- #station-2 -->
Station 1 split one step of growth into pieces. Here those pieces run across time, from time 0 to time 1, so you can see how fast each one grows. Call how much you grow in one unit of time your **speed**.

Each piece adds 1/<span class="v">n</span> of your size in 1/<span class="v">n</span> of the time. So during a piece you grow at a speed equal to your size, but only your size **when the piece began**. Partway through, you've grown and the speed hasn't caught up. The next piece starts from the new size and speeds up to match. That catching up is the growth on growth.

More pieces catch up more often, and their corners close in on the smooth teal curve. The curve never falls behind: at every moment its speed equals its size, so **it always grows exactly as fast as it is big**. Drag along it and the dashed line shows its speed as a slope.

Start at 1 and grow that way for one unit of time, and you reach 2.71828…. **That's what <span class="v">e</span> is: how big 1 gets in one unit of time when it always grows as fast as it is big.** Station 1's landings crept up on it because finer pieces kept their speed closer to their size, and none of them could grow faster than the curve.

Press **Keep going** and run to time 2. The second unit of time starts from <span class="v">e</span> and still grows as fast as it is big, so it does to <span class="v">e</span> what the first did to 1: it multiplies by <span class="v">e</span> again, to <span class="v">e</span> × <span class="v">e</span>. Each unit of time multiplies by <span class="v">e</span>, so after time <span class="v">x</span> you're at <span class="v">e</span><sup><span class="v">x</span></sup>. Station 3 builds those powers.

<!-- #station-3 -->
Station 2 ran the curve for two units of time and landed on <span class="v">e</span> × <span class="v">e</span>. Station 1's recipe can do the same. Call how much you grow by the **push**. Growing by all of yourself, as Station 1 did, is a push of 1, and a push of 1 **multiplies by <span class="v">e</span>**.

The recipe takes any push <span class="v">x</span>, not just 1: multiply by 1 + <span class="v">x</span>/<span class="v">n</span>, <span class="v">n</span> times. In one piece, a push of 2 takes 1 to 3, growing by twice yourself. Push by 2 and look halfway. The first half of the steps push by 1 in <span class="v">n</span>/2 pieces, which is exactly Station 1's recipe, so they land near <span class="v">e</span>. The second half do it again from there.

So you land near <span class="v">e</span> × <span class="v">e</span>, and the recipe settles on **<span class="v">e</span><sup><span class="v">x</span></sup>, <span class="v">e</span> raised to the power <span class="v">x</span>**. Pushes add while the results multiply.

<!-- #station-4 -->
Every push so far went forward, along the number line. Stand a second number line upright through 0 and the line becomes a plane, the plane of [complex numbers](/complex-numbers/), where multiplying by <span class="v">i</span> turns a number a quarter turn. Now push sideways. Split a push of <span class="v">iθ</span> into <span class="v">n</span> pieces, and each piece multiplies by 1 + <span class="v">iθ</span>/<span class="v">n</span>.

To see what one piece does, call wherever you are <span class="v">z</span>. Multiplying it out, <span class="v">z</span>(1 + <span class="v">iθ</span>/<span class="v">n</span>) = <span class="v">z</span> + (<span class="v">θ</span>/<span class="v">n</span>)<span class="v">iz</span>: you keep <span class="v">z</span> and add a small piece of <span class="v">iz</span>, which is <span class="v">z</span> turned a quarter turn. So the piece is **at right angles** to the line from 0 to <span class="v">z</span>, and it takes you to the amber point <span class="v">z′</span> = <span class="v">z</span>(1 + <span class="v">iθ</span>/<span class="v">n</span>). Drag <span class="v">z</span> anywhere and the piece turns with it.

Slide **Pieces taken** to keep going: <span class="v">z′</span> becomes the new <span class="v">z</span>, and the next piece is at right angles to that, so it leans further round. The dashed circle runs through where you started. A pure turn would keep you on it, but every piece also stretches you a little, so the walk drifts outward.

Then shrink the pieces with the **Piece size** slider: **a small sideways piece turns you by about its own size, in radians, and hardly stretches you at all.**

<!-- #station-5 -->
Station 1 started at 1 and multiplied by 1 + 1/<span class="v">n</span>, <span class="v">n</span> times, so each piece added 1/<span class="v">n</span> of what you had. Change just one thing: make each piece <span class="v">i</span>/<span class="v">n</span> of what you have, and multiply by 1 + <span class="v">i</span>/<span class="v">n</span> instead. Each piece is now 1/<span class="v">n</span> of where you are, turned a quarter turn, so it pushes sideways, and Station 4 showed that it turns you by about 1/<span class="v">n</span> of a radian. All <span class="v">n</span> pieces together turn you about 1 radian.

It's Station 3's recipe with <span class="v">x</span> = <span class="v">i</span>, so the sideways walk settles on **<span class="v">e</span><sup><span class="v">i</span></sup> ≈ 0.5403 + 0.8415<span class="v">i</span>**, one radian round the circle. There's no π in it. Both walks on the board use the same <span class="v">n</span>: the forward one is Station 1's, heading for <span class="v">e</span>.

<!-- #station-6 -->
Station 3 took Station 1's recipe and pushed by any <span class="v">x</span>. Do the same with Station 5: push sideways by <span class="v">iθ</span>, so each of the <span class="v">n</span> pieces multiplies by 1 + <span class="v">iθ</span>/<span class="v">n</span>. Each piece turns you about <span class="v">θ</span>/<span class="v">n</span> radians, so together they walk a distance <span class="v">θ</span> round the circle of radius 1, and as <span class="v">n</span> grows the walk settles on <span class="v">e</span><sup><span class="v">iθ</span></sup>. With a few pieces, a small square at each corner marks the right angle.

Pushes add while results multiply, just as in Station 3. A push of 2<span class="v">i</span> is two pushes of <span class="v">i</span> in a row, so <span class="v">e</span><sup>2<span class="v">i</span></sup> = <span class="v">e</span><sup><span class="v">i</span></sup> × <span class="v">e</span><sup><span class="v">i</span></sup>, two radians round. Halfway round the circle is π radians, so a push of <span class="v">i</span>π lands on −1.

<!-- #station-7 -->
Each sideways piece is at right angles to the line from 0, so it slides along the circle instead of away from it. Pushing sideways by <span class="v">θ</span> walks a distance <span class="v">θ</span> around the circle.

So here is <span class="v">e</span><sup><span class="v">iθ</span></sup> without any pieces: take the number line from 0 to <span class="v">θ</span>, stand it up at 1, and wrap it around the circle. Every number <span class="v">t</span> on it lands on <span class="v">e</span><sup><span class="v">it</span></sup>. The circle is 2π around, so π/2 reaches a quarter of the way, at <span class="v">i</span>, and π reaches exactly halfway, at −1. Halfway is two quarter turns, so **<span class="v">e</span><sup><span class="v">iπ</span></sup> = <span class="v">i</span> × <span class="v">i</span> = −1**, which is Euler's identity, <span class="v">e</span><sup><span class="v">iπ</span></sup> + 1 = 0.

<!-- #station-8 -->
Stations 6 and 7 found the same thing two ways. Put plainly, **<span class="v">e</span><sup><span class="v">iθ</span></sup> is where you end up after walking a distance <span class="v">θ</span> round the circle from 1.** Nothing gets added to 1. You only ever multiply, and each symbol has its own job.

<span class="v">i</span> sets the direction, <span class="v">θ</span> sets how far, π comes from the circle, and <span class="v">e</span> names where you land. Walk the circle and the tray shows each one at work.

<!-- #station-9 -->
Station 3 pushed forward and Station 6 pushed sideways. Push at a slant and you do both. Each piece multiplies by 1 + (<span class="v">a</span> + <span class="v">bi</span>)/<span class="v">n</span>: the forward part <span class="v">a</span> stretches and the sideways part <span class="v">b</span> turns.

You land on <span class="v">e</span><sup><span class="v">a</span>+<span class="v">bi</span></sup>, stretched to <span class="v">e</span><sup><span class="v">a</span></sup> and turned <span class="v">b</span> radians, so **<span class="v">e</span><sup><span class="v">a</span>+<span class="v">bi</span></sup> = <span class="v">e</span><sup><span class="v">a</span></sup> × <span class="v">e</span><sup><span class="v">bi</span></sup>**, a stretch times a turn. In between, the walk spirals.

<!-- #notes -->
- **<span class="v">e</span> grows at the rate of its own size.** Each piece adds 1/<span class="v">n</span> of what you have now, so the bigger you get, the faster you grow. That's why <span class="v">e</span> turns up wherever something grows or shrinks in proportion to how much there is: money earning interest, a population with room to spread, a cup of tea cooling toward room temperature.
- **The last piece adds about <span class="v">e</span> times the first.** In Station 1 the first of a million pieces adds a millionth of 1, and the last adds a millionth of nearly <span class="v">e</span>. Growth on growth, all the way up.
- **Pushes add, results multiply.** Pushing by 2 is pushing by 1 twice, so <span class="v">e</span><sup>2</sup> = <span class="v">e</span> × <span class="v">e</span>. The same rule works sideways: turning by <span class="v">θ</span> then by <span class="v">φ</span> is turning by <span class="v">θ</span> + <span class="v">φ</span>, so <span class="v">e</span><sup><span class="v">iθ</span></sup> × <span class="v">e</span><sup><span class="v">iφ</span></sup> = <span class="v">e</span><sup><span class="v">i</span>(<span class="v">θ</span>+<span class="v">φ</span>)</sup>. That's the complex numbers rule that angles add, written as powers.
- **<span class="v">e</span><sup><span class="v">iθ</span></sup> isn't <span class="v">e</span> multiplied by itself <span class="v">iθ</span> times.** That has no meaning. For a complex power, the recipe is what the power means, and it earns the name by following the rule above.
- **Why radians.** Station 7 wraps the number line around a circle of radius 1, so a length along the line becomes the same length of arc. An angle measured by its arc on a circle of radius 1 is an angle in radians. In degrees the wrap would need stretching by π/180, which is why <span class="v">e</span><sup><span class="v">iθ</span></sup> = cos <span class="v">θ</span> + <span class="v">i</span> sin <span class="v">θ</span> only works with <span class="v">θ</span> in radians.
- **Every number is a stretch and a turn.** Any complex number can be written <span class="v">r</span><span class="v">e</span><sup><span class="v">iθ</span></sup>: a length <span class="v">r</span> and an angle <span class="v">θ</span>. Multiplying two of them multiplies the lengths and adds the angles in one step.
- **Five numbers in one line.** <span class="v">e</span><sup><span class="v">iπ</span></sup> + 1 = 0 uses 0, 1, <span class="v">e</span>, <span class="v">i</span>, and π once each, and nothing else. Read through Station 7, it says something plainer: walk halfway round a circle and you face the other way.

<!-- #history -->
- **Found before anyone noticed it.** In 1618 an appendix to an English edition of John Napier's work on logarithms gave a table of what we'd now call natural logarithms, logarithms to the base <span class="v">e</span>. ([Logarithms](../logarithms/) explains what a logarithm counts.) It carried no author's name, though it was probably by William Oughtred, and nobody picked out the base as a number worth naming.
- **A question about interest.** Jacob Bernoulli worked on interest added more and more often: a year's interest of 100% added all at once, or in two halves, or monthly, or every instant. That's Station 1's recipe, (1 + 1/<span class="v">n</span>)<sup><span class="v">n</span></sup>. He published it in 1690 and showed that however often the interest is added, the total stays between 2 and 3.
- **Euler gave it its letter.** Leonhard Euler wrote <span class="v">e</span> for the number in a paper on firing cannons, written in 1727 or 1728 and not printed until 1862. He used it again in a letter to Christian Goldbach on 25 November 1731, and in print in his <i>Mechanica</i> of 1736. Nobody knows why he picked <span class="v">e</span>. It almost certainly wasn't for his own name.
- **The recipe, in Euler's words.** In his <i>Introductio in analysin infinitorum</i> of 1748, Euler wrote <span class="v">e</span> as (1 + 1/<span class="v">i</span>)<sup><span class="v">i</span></sup> and <span class="v">e</span><sup><span class="v">z</span></sup> as (1 + <span class="v">z</span>/<span class="v">i</span>)<sup><span class="v">i</span></sup>, Stations 1 and 3 with an infinitely large number of pieces. A chapter later he put a sideways push through the same recipe, (1 + <span class="v">v</span>√−1/<span class="v">i</span>)<sup><span class="v">i</span></sup>, and reached <span class="v">e</span><sup><span class="v">v</span>√−1</sup> = cos <span class="v">v</span> + √−1 sin <span class="v">v</span>, which is Station 6. His <span class="v">i</span> was that infinitely large number, not √−1. He only started writing <span class="v">i</span> for √−1 in 1777.
- **Nobody knows who first wrote <span class="v">e</span><sup><span class="v">iπ</span></sup> + 1 = 0.** Roger Cotes had the formula in a disguised form, in the language of logarithms, in 1714, and Euler published it plainly in 1748. Either one gives Euler's identity in a line, but the historian Robin Wilson found that neither seems to have written it down, and that it's unknown who first did.
- **<span class="v">e</span> never settles into a pattern of digits.** Euler proved in 1737 that <span class="v">e</span> isn't a fraction, so its decimals never repeat. In 1873 Charles Hermite went further and proved that no equation with whole-number coefficients has <span class="v">e</span> as a solution, so <span class="v">e</span> is transcendental. It was the first number shown to be transcendental that wasn't built for the purpose.

<!-- #sources -->
- John Napier, <i>A Description of the Admirable Table of Logarithmes</i>, translated by Edward Wright (London, 1618 edition), with its anonymous appendix.
- Jacob Bernoulli, "Quaestiones nonnullae de usuris, cum solutione problematis de sorte alearum," <i>Acta Eruditorum</i> (May 1690), pp. 219–223.
- Leonhard Euler, "Meditatio in experimenta explosione tormentorum nuper instituta" (written 1727 or 1728), printed in his <i>Opera postuma</i> (St Petersburg, 1862).
- Leonhard Euler, letter to Christian Goldbach, 25 November 1731, in P. H. Fuss, ed., <i>Correspondance mathématique et physique</i>, volume 1 (St Petersburg, 1843), pp. 56–60.
- Leonhard Euler, <i>Mechanica</i>, volume 1, chapter 2, §171 (St Petersburg, 1736).
- Leonhard Euler, "De fractionibus continuis dissertatio" (presented 1737, printed 1744).
- Leonhard Euler, <i>Introductio in analysin infinitorum</i>, volume 1, chapters 7 and 8 (Lausanne, 1748).
- Leonhard Euler, "De formulis differentialibus angularibus maxime irrationalibus, quas tamen per logarithmos et arcus circulares integrare licet" (presented 1777, printed 1794), for <span class="v">i</span> as √−1.
- Roger Cotes, "Logometria," <i>Philosophical Transactions of the Royal Society</i> (1714), reprinted in his <i>Harmonia mensurarum</i> (Cambridge, 1722).
- Charles Hermite, "Sur la fonction exponentielle," <i>Comptes rendus de l'Académie des sciences</i> 77 (1873).
- Eli Maor, <i>e: The Story of a Number</i> (Princeton University Press, 1994).
- Robin Wilson, <i>Euler's Pioneering Equation: The Most Beautiful Theorem in Mathematics</i> (Oxford University Press, 2018), pp. 151–152.
- J. J. O'Connor and E. F. Robertson, ["The number e"](https://mathshistory.st-andrews.ac.uk/HistTopics/e/), MacTutor History of Mathematics.
