# Things To Keep In Mind
* Character’s Optimal Range
* Usual tropes (these are the norm, but can be broken if you know what you're doing)
* Up q - usually some sort of anti air
* Down aerial - usually spikes an opponent (sending them directly downward, which is deadly when not on the stage)
* Neutral aerial - usually hits on both sides of the character. This can be accomplished by making the whole character the hitbox (see: Lucas, pikachu, pit), by striking on both sides of the character (robin, roy) or by striking in a wide arc around the character (shulk, ike). 
* Up W - usually a character's recovery. Provides some amount of vertical mobility, while usually putting out a hitbox of some kind. Some characters may further supplement their recovery with a side W which provides horizontal mobility. Notably, characters with many jumps may trade the mobility of their up b for another more offensive or defense move (jigglypuff).
* Neutral W - Neutral W is also often the key for projectiles and charged moves.
* down W - characters with strange gimmicks will usually see them bound to one of these keys (usually down). This is also usually the key for defensive skills, like counters and reflectors, as well as ground pounds
* General rules to follow-
* Avoid placing consistent kill moves on W, as these can be used in the air and on the ground. A kill move with this amount of power should have a significant drawback (such as needing to charge before it can be used, or having a large amount of startup/end frames)
# Adding numbers to a skill
[x, y, z]
x - damage of the move
y - knockback of the move (0-10)
z - launch angle from x axis. Positive is up, negative is down
Average moves that are intended to kill will usually do so around 130-150%. Stronger attacks may kill starting from 90%. Any move which kills below 90% should have serious drawbacks such as a large startup or end time, or a negative effect applied to the user. Knockback values can be parsed as
0 - no knockback: 0
1 - pushes the opponent back just a few pixels at 0: kills at 700+
2 - pushes the opponent back 0.5 character lengths at 0: kills at 500+
3 - pushes the opponent 1 character length at 0, kills at very high percents: 300+
4 - pushes a character off a platform at 0, kills at 200%:
5 - kills at 150%:
6 - kills at 130%:
7  - kills at 100%:
8 - pushes opponent 1/3rd of the stage at 0, kills at 80%:
9 - pushes the opponent half the stage away at 0, kills at 60%: 
10 - can push opponent across the stage at 0, kills at 40% scale: s 2.6-2.8, b 20, d 10

# More knockback stuff:
Knockback ranges
120+ kill
100 cross stage
70 half stage
10-20 jab range
Scale Stuff:
Most moves should scale to prevent any% combos that aren’t intentional
0.1-0.5 is a good range for scaling moves that aren’t meant to kill
