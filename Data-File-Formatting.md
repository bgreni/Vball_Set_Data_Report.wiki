
## Formatting
This is the formatting that I chose to use when creating the data tables, but do some poking around in [SetDataContainer.py](https://github.com/bgreni/Vball_Stats_Processor/blob/master/SetDataContainer.py), and [DataProcessor.py](https://github.com/bgreni/Vball_Stats_Processor/blob/master/DataProcessor.py) and you can easily change it to whatever you please in terms of symbols used to denote certain sets.

A full example data sheet can be found [here](https://github.com/bgreni/Vball_Stats_Processor/blob/master/Examples/Oct-18-vs-TWU.csv)

### Formatting that is actually enforced by the program
#### Column names
* set: an integer 1-5 denoting the set that the event occured
* situation: Can be from whatever set of situations you like, I use sr=serve receive, t=transition, fb=free ball
* score: the game score in the expected format yourScore-otherScore
* passer: just the number of the player that passed the ball
* location: what symbols you may use to denote pass position/quality [here](https://github.com/bgreni/Vball_Stats_Processor/blob/master/Examples/Setting%20Chart%20Pass%20Legend.pdf) is how the team I wrote this for handles it
* choice: a set of symbols denoting the position the setter chose to set, as well as a symbol for each run denoting what the setter told the middle to run. The symbols to use are enforced by the program.
* result: the number of the player that was set and the result of the attack, eg. "18K". Must use K=kill, C=continue and E=Error
* rotation: an integer 1-6 denoting the rotation the team was in for that event
run: whether the opposing team is currently "on a run". Meaning they have score multiple points in a row against you. Must be "yes" or "no", or if your team breaks the run with a kill, put "end" to denote a run-breaking decision.

#### Set Type Symbols
* BK: stands for "Black" or just a standard leftside set
* Red: A standard rightside set
* P: for pipe
* C: for C-ball
* 51
* 31
* 61
* FS: Just one that my team uses

#### Setter Call Symbols
To indicate what the setter has told the middle to run before the play if the middle is not in fact set, wrap the actual choice with one of the following
* (): The middle ran a 51
* []: The middle ran a 31
* <>: The middle ran a 61
eg. [BK] means a Black was set and the middle ran a 31 but was not set.