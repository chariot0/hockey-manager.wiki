The simulation of a match is resolved by a series of tests that occur over time.  These tests will determine the possession of the puck, what zone the puck is in and who scores a goal.  

All tests in the match are done by rolling a d100 (picking a random integer from 1-100) for each side.  Each side's roll would then be subtracted from their skill used and whoever has a larger number wins the contest.  In case of ties the defender (or home team in the case of face-off) always wins.  In the case that both sides end up with a negative number, there is no winner for the contest.  

Each side has a chance to roll a critical success (critical) or critical failure (fumble).  A roll of 1 or 2 will result in a critical success and a 99 or 100 will result in a fumble.

Each test below describes the outcome of success, criticals and fumbles.

Every test will result a winner (None, Defender, Attacker), whether the winner had a critical (True/False) and whether the loser had a fumble (True/False).  Fumble's will only be counted if the opponent won the test.  If there is no winner, but one side fumbled, we just consider the contest to have no winner and ignore the fumble.

I have also added a note as to which attribute will be used, but this is not implemented yet.

### Face-Off

A face-off will occur when the puck is not in play.  If there is no zone defined then it is a center-ice face off.  Otherwise the zone will be one of the two ends of the ice (1 or 4).

**Attribute**: Center's Face-off

**Results**: The winner gets possession of the puck and becomes the attacker.  For center-ice face-offs, the winner gets possession of the puck in their defensive-side neutral zone. If there is no winner, the puck is loose.

**Fumble**: If the losing team fumbles, the winning team gets a breakaway (see below).

**Critical**: On a critical success the winning team moves forward one zone.  If they are already in the attacking zone, they get a bonus to the securing a shot test (see below).

**Time Spent**: 2

### Reclaiming the puck

A reclaiming-the-puck test will occur when the puck is in-play but no one is in possession of the puck.

**Attribute**: Line-up Average Offensive 

**Results**: The winner gets possession of the puck in the current zone and becomes the attacker. If there is no winner, the puck stays loose.

**Fumble**: If the losing team fumbles, the winning team gets a breakaway (see below).

**Critical**: On a critical success the winning team moves forward one zone.  If they are already in the attacking zone, they get a bonus to the securing a shot test (see below).

**Time Spent**: 3

### Moving the puck

A moving-the-puck test will occur when the puck is in-play, one team has possession of the puck (the attacker), and the attacker is not in the attacking zone.

**Attributed Used**: Line-up Average Offensive vs Line-up Average Defensive

**Results**: If the attacker wins, they move forward one zone.

**Fumble**: If the defender fumbles, the attacker gets a breakaway (see below).  If the attacker fumbles, the defender takes possession of the puck and gets a breakaway (see below).

**Critical**: If the attacker rolls a critical they move forward two zones.  In the event that they were already in the attacking-side neutral zone they can only move forward one zone and get a bonus on their securing a shot test (see below).

**Time Spent**: 5

### Securing a shot

A securing-a-shot test will occur when the puck is in-play, one team has possession of the puck (the attacker), and the attacker is in the attacking zone, and hasn't already secured a shot.

**Attributed Used**: Line-up Average Offensive vs Line-up Average Defensive

**Results**: If the attacker wins, they have secured a shot.

**Fumble**: If the defender fumbles, the attacker gets a large bonus to the taking a shot test (see below).  If the attacker fumbles, the defender gets possession of the puck and moves forward one zone.

**Critical**: If the attacker critical, they get a bonus to the taking-a-shot test (see below).

**Time Spent**: 5

### Taking a shot

A taking-a-shot test will occur when the attacking team has secured a shot.

**Attributed Used**: Line-up Offensive vs Goalie Blocking

**Results**: If the attacker wins, they have scored a goal, otherwise the puck is loose.

**Fumble**: If the attacker fumbles the defenders takes possession of the puck and moves forward one zone.

**Critical**: If the defender rolls a critical the defenders get the puck.

### Taking a shot (update)

The taking a shot test is handled differently.  Instead of comparing offense and defense skill rolls the shooter will perform a skill test first and if he succeeds the goalie will roll a skill test to block.  If the shooter succeeds the goalie will still need to have a final result that is higher than the shooter to have blocked the shot.

**Attribute Used**: Shooting

**Results**: From worst to best

On a fumble, the defensive team gets the puck and moves forward one zone.

On a miss, the puck is shot wide and is now loose.

On a success or critical success, the puck is shot on goal.

**Attribute Used**: Blocking

**Results**: From worst to best

On a fumble or a miss the shooter has scored a goal.

On a success the goalie blocks the shot.  If the success is by 25 or more, defense takes possession of the puck.

A critical success automatically results in a block unless the shooter also rolled a critical.


