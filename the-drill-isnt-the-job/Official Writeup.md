# The Drill Isn’t the Job

*The Combine’s Drop Drill Matches an NFL Pass Set for Half a Second*

At the NFL Combine, offensive linemen run the drop drill, the Combine’s version of a pass set. Watch Will Campbell from 0:17 to 0:21. He takes about two steps back, punches a pad held by a coach, gives a little more ground and turns to run. In an NFL game, those two steps are only the start of the job.

[Watch the Video on YouTube](https://www.youtube.com/watch?v=1PgnDYy0i0k&t=17s)

*Will Campbell at the 2025 NFL Combine. Video: New England Patriots on YouTube. Footage: NFL Media.*

Here is one of his drop drill reps next to one of his own NFL pass sets.

![Will Campbell's drop drill next to one of his NFL pass sets](images/campbell_drill_vs_nfl.gif)

*Figure 1. One of Campbell’s drop drill reps next to one of his own regular-season pass sets, seen from above and timed from his first step. We picked the NFL set closest to his typical one. Teal is slow and red is fast.*

The tracking data shows what’s missing. For most of the first second, his drill and his NFL set stay close. Then he slows down in the drill and speeds up in the game. After a second and a half he’s 2.3 yards deep in the drill and 2.9 in the NFL set, and he’s moving twice as fast in the NFL set (2.8 yards per second to 1.4).

That’s one lineman. We wanted to know if the same thing happens across the league’s young linemen, and whether a lineman’s drill tells you anything about his Sundays.

We found three things:

1. **The drill matches the first half second of an NFL pass set, then falls behind.** After a second and a half, the typical NFL lineman is 0.7 yards deeper and moving about twice as fast.
2. **A lineman’s drill numbers mostly don’t match his own NFL pass sets.** Getting deep quickly in the drill told us almost nothing about how he’d set in a game.
3. **Balance matters a little, and the drill data can’t show it.** A lineman allows slightly more pressure on snaps where his body and feet come apart. The Combine tracking doesn’t record which way he’s facing.

The fix we’d try first is simple: make the drill longer and faster, so it covers the part it’s missing.

## Who We Followed

Our group is 121 tackles, guards and centers from the 2023, 2024 and 2025 draft classes. From the Combine, we used the tracking data from their drills, including 231 drop drill reps. The drop drill ends in a sprint, so we cut each rep off before the sprint started.

From the NFL, we used game tracking from their regular-season pass-blocking snaps, along with whether each snap ended in a pressure allowed. We kept the 65 linemen with at least 100 of those snaps, which gave us 45,598 snaps.

## Finding 1: The Drill Starts Right, Then Falls Behind

Figure 2 puts the drill next to the real thing. Every thin line is one rep or one snap, and the white line is the typical path. The clock starts at the lineman’s first movement on both sides.

![Every drop drill rep next to NFL pass sets](images/drop_vs_nfl.png)

*Figure 2. The drop drill and NFL pass sets, seen from above. The lineman starts at the white dot and the quarterback is toward the bottom. Thin lines show every drill rep and 1,500 random regular-season snaps, all flipped to break to the same side. The white NFL line uses all 43,645 sets left after we removed plays where the lineman moved more than a yard upfield, such as screens.*

For the first half second you could hardly tell them apart. After that, the drill slows down:

| Time After First Movement | Depth, Drill (Yards) | Depth, NFL (Yards) | Speed, Drill (Yards per Second) | Speed, NFL (Yards per Second) |
| --- | --- | --- | --- | --- |
| 0.5 Seconds | 0.47 | 0.52 | 1.67 | 1.75 |
| 1.0 Second | 1.15 | 1.41 | 1.53 | 2.28 |
| 1.5 Seconds | 1.71 | 2.45 | 1.15 | 2.41 |

*Table 1. Median depth and speed in the drop drill and in NFL pass sets.*

The rest of the set is where the job gets hard. An edge rusher is trying to turn the corner, and the lineman has to keep gaining ground to stay in front of him.

**Part of the slowdown is built into the drill.** Every lineman hits a pad on every rep. In the clip, Campbell punches it about a second and a quarter after he starts moving, right around when the drill speed drops in Table 1. A lineman who stops to punch will slow down. So this doesn’t mean linemen are slow at the Combine. It means the drill only asks for about two steps of a real pass set.

Trimming the sprint could also take away a little speed at the end. We stopped the chart at 1.5 seconds because more than half of the drill reps were over by 2 seconds.

## Finding 2: A Lineman’s Drill Mostly Doesn’t Match His Own Pass Sets

A short drill could still be useful if the linemen who did it well went on to set the same way in games. So we compared 64 linemen with themselves on five things: depth after half a second, depth after one second, top speed, the angle of the set, and the time it took to get two yards deep. We adjusted the game numbers for position, down and distance, formation, length of the dropback and number of rushers.

On four of the five, there was almost no relationship (correlations between -0.11 and 0.00). Even at half a second, where the drill and the game look the same, a lineman’s depth in one told us almost nothing about his depth in the other.

The fifth came out backwards. Linemen who took longer to get two yards deep in the drill tended to get there *faster* than expected in games (r = -0.48, p = 0.002, 40 linemen). We couldn’t find a simple explanation, and it’s a small group, so we’re reporting it without building anything on it.

### Does Any Combine Number Point to Fewer Pressures?

We also checked 22 Combine measures: the 40, the 10-yard split, the 3-cone, the short shuttle, and six movement measures from each of three drills (the drop, the mirror and the wave, a change-of-direction drill). We compared each one with pressure allowed and with balance, which we explain below, after adjusting for size and position.

Out of 44 checks, two stood out. Both came from the drop drill. Linemen who kept more of their speed through a cut allowed a little less pressure (p = 0.041), and linemen who braked harder into a cut allowed a little more (p = 0.045).

With 44 checks, about two should show up by luck alone, so we wouldn’t draft on either one.

## Finding 3: Balance Matters a Little, and the Drill Can’t Show It

In a game, a lineman retreats in one direction while keeping his chest pointed at a rusher who is trying to turn him. Game tracking records which way he’s facing as well as which way he’s moving. The Combine tracking we had only records which way he’s moving.

We turned that into a number called **wobble**. In the first second after the snap, we measure the angle between where a lineman faces and where he’s going, then how much that angle jumps around. If it holds steady, his wobble is low. If his body and his feet come apart, it’s high.

![A steady and a wobbly pass set by Will Campbell](images/balance_hero_reg.gif)

*Figure 3. Two regular-season pass sets by Will Campbell, one of his steadier snaps and one of his wobblier ones, picked to show what wobble looks like. The white arrow is where his chest faces and the colored arrow is where he’s moving. On the left the angle holds steady (3 degrees of wobble) and the snap stays clean. On the right it swings (23 degrees), and he allows a pressure.*

Half a second after the snap, Campbell’s two sets look about the same, with 4 and 6 degrees of wobble. By one second it’s 3 against 23. If these were two drop drill reps, the Combine data would show us his path and his speed, but nothing about his chest and his feet coming apart. It’s only one example, so we checked every snap.

When a lineman wobbled more than he usually does, his odds of allowing pressure went up about 5% for each standard deviation (p = 0.002). That’s a small effect. Linemen allowed pressure on 8.2% of their steadier snaps and 8.7% of their wobblier ones, and 40 of the 65 did better when they were steady.

This is about a lineman compared with himself. It doesn’t work for ranking players: the 10 steadiest linemen allowed *more* pressure (10.3%) than the 10 wobbliest (8.1%). Part of that is position, since the steadiest ones are mostly tackles, who allow more pressure in general.

## What We’d Do With This

**The Combine:** Keep the drop drill and finish it. We’d change three things:

1. Don’t end the set after two steps. Have linemen keep retreating at game speed for at least two full seconds. The typical NFL lineman is 3.4 yards deep by then.
2. Have a coach with a pad keep coming and change his path, so the lineman has to react the way he does in a game.
3. Record which way he’s facing, so balance can be measured before the draft.

We can’t say yet that this version would predict NFL play any better. It would at least test the movement linemen make in games, and one draft class and its rookie season would be enough to start checking.

**Scouts:** Watch the drop drill for technique, but don’t move a lineman up or down the board for it. If you want to see how he finishes a set, go to his college tape, where there’s a rusher in front of him. A useful mark from our data is 2.4 yards per second at a second and a half, which is the typical NFL speed.

**Coaches:** Use wobble to find snaps worth watching. Pull a lineman’s wobbliest sets, and see whether the same rush move or the same side keeps showing up.

## What This Can’t Tell Us

- **The two sides of Figure 2 aren’t the same group.** The drill side includes linemen who haven’t played enough in the NFL to show up on the game side.
- **Games have a rusher.** Some of the extra speed comes from reacting to somebody who’s trying to get past him. A coach holding a pad isn’t trying to do that.
- **Small links could be hiding.** We had 65 linemen at most, and fewer for some measures. “No clear link” doesn’t mean these drills are useless.
- **Wobble may not cause pressure.** Getting beaten could be what makes a lineman wobble. Measuring only the first second helps with that but doesn’t rule it out.
- **We tried other ideas first.** We tested other measures and earlier versions of wobble before settling on this one, so the wobble result should be checked on new data.
- **Pressure depends on more than the lineman.** We didn’t adjust for how good the rusher was or how much help the lineman had.

The drop drill already has linemen moving in the right direction. It just needs to let them finish.

*Code: [The Drill Isn’t the Job (Kaggle Notebook)](https://www.kaggle.com/code/brianrager/the-drill-isn-t-the-job)*
