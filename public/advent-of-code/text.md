<!-- #intro -->

[Advent of Code](https://adventofcode.com) is a calendar of programming puzzles, one a day from December 1st. Many of them have a picture hiding inside: a cave of flashing octopuses, a sheet of paper folding up into letters, a guard pacing a room. Open a door on the calendar to read the idea behind a puzzle in a few sentences and watch a solution work through it, one step at a time. {.lede}

Every puzzle comes in two parts, and the second often needs a new idea. Switch parts with the buttons or <kbd>1</kbd> and <kbd>2</kbd>. Press Step or <kbd>N</kbd> to move forward and Back or <kbd>B</kbd> to go back. <kbd>P</kbd> plays and pauses, <kbd>R</kbd> rewinds, <kbd>E</kbd> runs to the end, and <kbd>S</kbd> deals a new input. On a wide screen, the button under the board spreads the door across the window. {.howto}

<!-- #2017-03 -->

Squares are numbered in a spiral out from 1, and your input names one square.

<!-- #2017-03-part-1 -->

**How many steps is it from your square back to square 1?** Data moves one square at a time: up, down, left, or right. Every ring of the spiral ends at an odd square: 1, 9, 25, 49. Ring *k* is *k* steps from the middle of each of its sides and 2*k* from its corners, so the walk from any square is *k* plus how far it sits from the nearest middle. Step out ring by ring to find yours. A big input sits a few hundred rings out, and you never need to number the squares in between.

<!-- #2017-03-part-2 -->

**The spiral is filled in again, and each square gets the sum of the filled squares touching it. What's the first value larger than your input?** Each new square adds up the neighbors that already have a value, up to eight of them. The sums grow so fast that this part never leaves the first few rings, even for an input in the hundreds of thousands.

<!-- #2021-05 -->

The ocean floor is lined with hydrothermal vents, given as lines from one point to another, like `0,9 -> 5,9`. Every line runs across, down, or at exactly 45 degrees. **Count the points where at least two lines overlap.**

<!-- #2021-05-part-1 -->

Part 1 counts only the lines that run straight across or straight down. Each line adds 1 to every point it covers. Points covered once are drawn faint, twice in red, and three or more times in gold, and the answer is how many points have 2 or more.

<!-- #2021-05-part-2 -->

Part 2 adds the diagonal lines. A diagonal steps one across and one up or down at a time, so it covers whole points just like the straight lines, and the same counting works. Watch the new overlaps appear where the diagonals cross the straight lines and each other.

<!-- #2021-06 -->

Every lanternfish carries a countdown timer. Each day the timer drops by 1. A fish whose timer is at 0 resets to 6 and makes a new fish with its timer at 8.

<!-- #2021-06-part-1 -->

**How many fish are there after 80 days?** The top of the board keeps a list with one entry per fish, the way the puzzle tells it. The bottom keeps nine numbers instead: how many fish have timer 0, how many have timer 1, and so on up to 8. **A day is one turn of those nine numbers.** Every count moves down one place, and the fish at 0 join the 6s and add as many 8s. For 80 days a list of every fish still fits in a computer, though it soon outgrows the board.

<!-- #2021-06-part-2 -->

**How many fish are there after 256 days?** The list roughly doubles every week, so it outgrows the board in a few weeks and any computer's memory long before day 256. The nine numbers never grow in number, only in size. Press End and 256 days take 256 small turns, though the answer has more than ten digits.

<!-- #2021-09 -->

A map of the cave floor gives the height of each square, from 0 to 9. Smoke flows downhill and collects in the low spots.

<!-- #2021-09-part-1 -->

**Find the low points, the squares lower than all four of their neighbors: up, down, left, and right.** A low point's risk level is its height plus 1, and the answer is the sum of them all. The scan checks each square against its neighbors. Squares on an edge or in a corner have fewer neighbors to beat.

<!-- #2021-09-part-2 -->

**A basin is every square that flows down to one low point, and 9s belong to no basin. Multiply the sizes of the three largest basins.** The fill starts from every low point at once and spreads one square further each step until it meets the 9s, which wall the basins off from each other. Then the three largest light up.

<!-- #2021-11 -->

A cave holds a grid of octopuses, each with an energy level from 0 to 9. Each step, every octopus gains 1 energy. One that goes above 9 flashes and gives 1 energy to each of its eight neighbors, which can push them over 9 so they flash too. An octopus flashes at most once a step, and every one that flashed ends the step back at 0.

<!-- #2021-11-part-1 -->

**How many flashes are there in 100 steps?** Each press of Step shows one stage of a step: the gain, then each wave of new flashes, then the reset. A flash only gives energy to neighbors that haven't flashed yet, so every chain dies out within the step.

<!-- #2021-11-part-2 -->

**What's the first step where every octopus flashes at once?** Keep going past step 100 and watch the octopuses that reset together. **They climb together and flash together**, and the group grows until it takes in the whole grid.

<!-- #2021-12 -->

A map lists the passages between caves, like `start-A` and `A-end`. Big caves, written in capitals, can be visited any number of times. Small caves, in lowercase, are more limited. Every path runs from start to end.

<!-- #2021-12-part-1 -->

**How many paths visit each small cave at most once?** The search goes depth first, one cave a step. It takes the first exit it hasn't searched, and when it reaches end or a dead end it backs up to the last cave with an exit left. The number on an exit counts the paths found that way, and it fills in green once everything past that exit is searched. **A cave's count is the sum of its exits' counts**, so the answer is the sum at start.

Walk it yourself, too. Tap any cave with a green ring to go there, or a cave behind you to back up. Step searches on from wherever you stop.

<!-- #2021-12-part-2 -->

**Now one small cave per path may be visited twice**, though start and end still only once. The search carries one more fact along each path: whether it has spent its second visit yet. Until it has, the small caves behind you stay open, and that multiplies the number of paths many times over. The cave visited twice is ringed in gold.

<!-- #2021-13 -->

A sheet of transparent paper has dots on it, given as x,y positions, and a list of lines to fold along. Folding along *x* = *n* flips everything right of the line over onto the left, so a dot at *x* lands at *n* − |*x* − *n*|. Folding along *y* = *n* flips the bottom up the same way. Dots that land on each other become one dot.

<!-- #2021-13-part-1 -->

**How many dots are left after the first fold?** Press Step to make it. The flap swings over the line, and every dot on it lands at its mirror image. Count the dots once, even where two landed together.

<!-- #2021-13-part-2 -->

**Make every fold. What capital letters do the dots spell?** Each fold is the same small formula applied to every dot, so the solution keeps a list of positions and never needs a grid for the paper. The view closes in on the smaller sheet after each fold until the letters appear.

<!-- #2021-15 -->

The cave walls are covered in chitons, and a map gives the risk of entering each square, from 1 to 9. You start in the top left, moving up, down, left, or right, and need to reach the bottom right. **Find the path with the lowest total risk.**

<!-- #2021-15-part-1 -->

The search is Dijkstra's algorithm. It settles squares in order of how cheaply they can be reached, so once a square is settled, its cost is final. Each step of the board settles every square that costs exactly one more than the last. The settled region spreads out faster where the risks are low, until it reaches the far corner.

**Then the path is traced back, one square a step.** What a square costs is its own risk plus the cost of the square before it. Take the risk away, and the path came from a neighbor that costs exactly what's left. On a small map, the squares around the end of the line show their costs so you can check.

<!-- #2021-15-part-2 -->

**The full map is five times bigger each way.** Tile the map 5 × 5, adding 1 to every risk for each tile to the right or down, with 10 wrapping back around to 1. The same search works, now on 25 times as many squares.

<!-- #2024-06 -->

A guard walks a map from the `^`, moving forward until something blocks the way, then turning right. Sooner or later the guard walks off an edge.

<!-- #2024-06-part-1 -->

**How many squares does the guard visit?** Step along the walk. Each square counts once, however many times the guard crosses it.

<!-- #2024-06-part-2 -->

**In how many places would one new obstacle trap the guard in a loop?** Only squares on the guard's walk are worth trying, since an obstacle anywhere else would never be met. Two shortcuts keep the trials quick. **A trial starts where the guard first reaches the new obstacle**, because the walk up to there is the same as before. **A loop always repeats a turn**, so a trial remembers only its turns and stops when it makes one a second time. Red trails are loops. Faded ones walk off the map.

<!-- #notes -->

- **The trick is often a smaller state.** The lanternfish trade a list of every fish for nine numbers. The origami keeps a list of dots and never draws the paper. The guard's trials remember turns rather than every step. Each door shows the bigger version next to the smaller one where it can.
- **Part 2 is where the puzzle bites.** Part 1 can often be solved the way the puzzle tells it. Part 2 makes the input bigger, the run longer, or the rules looser, until that way stops working and you need the idea behind it.
- **Small inputs explain, puzzle-sized ones convince.** A small input is about the size of a puzzle's worked example, so you can follow every square. A puzzle-sized input matches the size of a real one, so you can see why the shortcut matters.
- **These inputs are made up.** Advent of Code asks people not to share their puzzle inputs, so every door deals its own, shaped like the real thing. Press New input for another. Some have to be built with care. The guard's maps are laid out from the walk, because scattered obstacles almost always let the guard out in a few dozen steps. The smoke basins grow outward from their low points, so each basin has exactly one, as the puzzle promises.
- **Bring your own.** Choose Yours and paste your real input. The script on this page reads it in your browser, and it isn't saved or sent anywhere.
- **The drawings follow real solutions.** Each door links to the Elixir solution its drawing follows. The page redoes the work in JavaScript one step at a time, so there's something to watch between the input and the answer.

<!-- #sources -->

- Eric Wastl, [Advent of Code](https://adventofcode.com): 2017 Day 3, "Spiral Memory"; 2021 Day 5, "Hydrothermal Venture"; 2021 Day 6, "Lanternfish"; 2021 Day 9, "Smoke Basin"; 2021 Day 11, "Dumbo Octopus"; 2021 Day 12, "Passage Pathing"; 2021 Day 13, "Transparent Origami"; 2021 Day 15, "Chiton"; 2024 Day 6, "Guard Gallivant". Linked from each door.
- Eric Wastl, [About Advent of Code](https://adventofcode.com/about), for the request not to copy or redistribute puzzle inputs or text.
- [sdball/advent-of-code](https://github.com/sdball/advent-of-code), the Elixir solutions these drawings follow.
