**Note:** not currently implemented

The hockey player's attributes determine how good they are at different areas of the game.  Forwards and Defenders, AKA Skaters, have different attributes from Goalies.  All attributes range from 50-100.

### Skater Attributes

**Shot Accuracy** - This attribute determines how well the character shoots a puck.  It is used to determine whether a goal is scored.

**Face Off** - Determines the characters ability to win a face off.

**Passing** - This attribute determines how well a character is at passing the puck to another player.  This attribute is used to determine the overall offensive attribute.

**Puck Handling** - This attribute determines how well a character can manage their possession of the puck.  A character with a higher puck handling skill will have a better chance of moving the puck to the next zone.  This attribute is used to determine the overall offensive attribute.

**Skating** - This attribute determines how well a character skates.  This attribute is used for both the overall offensive and overall defensive attribute.

**Poke Check** - This attribute determines how well the character can use their stick to steal the puck from another character.  A higher poke check skill means the character will have a better chance at causing a turnover.  This attribute is used to determine the overall defensive attribute of a character.

**Checking** - This attribute determines how skilled a character is at smashing into another character or smashing a character into the boards.  This attribute is used to determine the overall defensive attribute of a character.

**Overall Offensive** - This attribute is an average of the Passing, Puck Handling and Skating attributes.

**Overall Defensive** - This attribute is an average of the Skating, Poke Check and Checking attributes.

### Additional Skater Attributes

*These are stats that I want to add but I'm not sure how they will work.*

**Potential** - This stat determines what the potential of this character is.  The higher the potential the better this character will get.  A rookie scouted out to be the "next Wayne Gretzky" may have stats in the 70's and 80's but have a high potential.  Potential is just that, it doesn't mean that the character will in fact realize his full potential, this is up to the coach.

**Toughness** - This stat would be used to determine the characters resistance to getting injured as well as how quickly they would return from injury.  Characters with a higher Toughness rating will be less likely to be injured and when they do get injured they will recover quickly.

**Discipline** - This stat is used to resist taking penalties.  Characters with lower Discipline are more likely to cause and be called on for penalties.

**Fighting** - Characters with a high fighting skill will cause fights during the game.  The stat will also be used to determine if they win the fight.  Winning fights can give a team momentum and give them a temporary bonus.

**Endurance** - This stat will determine how long the character can stay on the ice before becoming tired.  A tired character gets a temporary loss of stats.  This stat may also determine how quickly the character recovers and is able to play again.  Forwards should be able to last roughly 45 seconds on the ice without negative effects.  Defensemen can last 60 seconds.  Being on the defensive in the defensive zone may tax a player further.  One idea is to have the skater's attributes reduced by 5 every Endurance/10 seconds.  So a character with an endurance of 80 will be able to stay on the ice for 45 seconds, then after 8 seconds, all of their attributes will be reduced by 5 points.  Possibly have the amount that the stat is reduced by depending on the endurance stat itself, so that a character with a higher endurance will lose less than a character with a lower endurance.  Perhaps, 100-Endurance/10.  So a character with 80 endurance will lose 2 (100-80/10) every 8 (80/10) seconds.

**Recovery** - This stat determines how long it takes for the character to recover from fatigue.  A character recovers 1 point of their attributes every 100-Endurance/10 seconds.  So a character with an endurance of 80 recovers 1 attribute point every 8 (80/10) seconds.

**More on Endurance and Recovery** - A character can be on the ice a number of seconds equal to 10 + Endurance/2.  So a character with an endurance of 80 can be on the ice for 50 (10 + 80/2) seconds.  This gives a range of 35 - 60 seconds depending on a character's endurance.  Character’s recover in 60 + 100-Recovery seconds.  So a character with a recovery of 80 would recover in 80 (60 + 100 - 80) seconds. Characters recover in 60-110 seconds.  A character who returns to the ice before they are full recovered come back with an effective endurance of  Number of seconds spent recovering / Number of seconds to recover \* Endurance.  So our character with an endurance of 80 is fatigued and goes back to the bench and only spends 40 seconds there.  His effective endurance for his next shift is 40 (40/80 * 80).

### Goalie Attributes

**Blocking** - This attribute is used to determine if the goalie blocks a shot.

### Additional Goalie Attributes
*As above, these are stats I have in mind, but I'm not certain how they will be used.*

**Endurance** - This attribute will determine how many games a goalie can play before becoming fatigued.
Puck Handling - This attribute will determine how well the goalie can manage the puck.  A higher puck handling skill will result in the goalie keeping control of the puck more often after he's blocked it.

**Poke Check** - This attribute is a sign of how well the goalie can knock the puck off the attacker before they even get a shot in.  This attribute could be factored into the Reclaiming the Puck test.  One way of using this might be giving the defending team a bonus of 10% of the goalies poke check attribute during Securing a Shot tests.

**Passing** - How well a goalie passes is determined by this attribute.  A goalie with a good passing score can get their team moving out of their defending zone and start them up the ice quickly.

**Blocking by Area** - There are five areas that a skater can take a shot on the net.  High Glove side, Low Glove side, High Stick side, Low Stick side, and Five-Hole.  A goalie might have a rating per area.  Scouts might then be used to determine where the goalie's weakness is and then the players can be trained to shoot for that location.
