When you use GD Analyst to analyze a box score, you will be presented with a table with many columns. In order to maximize the available space, the column headers use abbreviations or acronyms. While you can hover your mouse over each column header to see a brief explanation, the glossary below will help provide more details.

GD Analyst parses each box score to extract data that can be structured and analyzed. Each row in the table represents one single play from the box score. The only plays that are not captured are kicking plays (e.g. kickoffs, punts, field goals). 

## G = Game
Which game this row belongs to.

## T = Team
Which team is on offense for this play.

## Qtr = Quarter
The current quarter.

## Clk = Clock
How much time is on the clock when the play started represented in minutes and seconds format (MM:SS). Each quarter has 15 minutes.

## FP = Field Position
The current field position on a scale from 0-100. If the offensive team is on their own 25 yard line, then it will show "25". If the offensive team is on the opponent's 25 yard line, then it will show "75".

## Dn = Down
The current down - 1, 2, 3, or 4.

## Dst = Distance
The distance remaining for the offensive team to make a 1st down.

## OF = Offensive Formation
Which offensive formation was run.
* IForm = I-Formation
* Pro = Pro Set
* NDBox = Notre Dame Box
* WB = Wishbone
* Shot = Shotgun
* Trips = Trips

## DF = Defensive Formation
Which defensive formation was run.
* 3-4
* 4-4
* 4-3
* 5-2
* Nickel
* Dime

## DT = Defensive Tendancy
Indicates whether the defense was playing Run or Pass.
* Rn = Run
* PsS = Pass Short
* PsM = Pass Medium
* PsL = Pass Long

## Blz? = Blitz
Indicates if the defensive team had a player blitz. If they did blitz, this column will attempt to determine which position blitzed. Depending on the defensive formation, the possible blitzers could be LB1 through LB4, CB1 through CB4, SS, and FS. Please note that the identification of the blitzer is done by the player's last name. If a defensive lineman has the same last name as a LB or DB on your team, you may see a "DL" was blitzing, which is not possible in the game.

## OT = Offensive Play Type
Whether it was a running play or a passing play.
* Rn = Running Play
* Ps = Passing Play

## RD = Run Direction
Indicates the run direction.
* In = Inside running play
* Out = Outside running play
* Scr = QB scrambled
* Sck = QB was sacked
* Knee = QB took a knee

## Prs = Defensive Pressure on QB (hidden by default)
Indicates how much defensive pressure was being applied to the quarterback on a scale of -2 to 4.
* -2 = Offensive line was providing great protection
* -1 = Offensive line got the first step on the defense
* Blank = Not used. Unable to determine the pressure.
* 1 = Defensive line got the first step on the offense
* 2 = Defensive line was starting to break through
* 3 = Defensive line broke through and provided great pressure
* 4 = Quarterback was sacked

## PD = Pass Depth
Indicates the depth of the pass that was thrown.
* VS = Very Short
* S = Short
* M = Medium
* L = Long
* D = Deep

## Cvrg = Coverage by Defensive Player
Indicates which defensive position player was providing coverage on the intended target of the pass. This will be a LB or DB position. Sometimes you may see multiple positions listed because two defensive players were covering the same offensive player. Please note that identificaiton is not perfect because it is done using the defensive player's last name. If any defensive players share the same last name, they may not be correctly identified by the app.

## Cvr = Covered
Indicates how good the coverage was.
* WO = Wide open
* C = Covered
* WC = Well Covered

## Prg = QB Pass Progression
Indicates how many pass progressions the QB went through before attempting the pass.
* 1 = attempted pass to first progression
* 2 = attempted pass to second progression
* 3 = attempted pass to third progression
* 4 = attempted pass to fourth progression
* 5 = attempted pass to fifth progression

## Prgx  = QB Pass Progression Details (hidden by default)
This gives a more detailed view of the progression that the QB went through. With each progression, it will attempt to tell you the targeted offensive position, the defensive position in coverage, how good was the coverage, and the pass depth. For example, you may see something that looks like this:
| Prgx | Detailed explanation |
| ---- | -------------------- |
|1: TE,LB1,C,S.| First progression was to TE who was covered by LB1 at Short depth.|
|2: RB1,LB2,_,VS.| Second progression was to RB1 with LB2 in coverage ('_' unknown how good coverage was) at Very Short depth.|
|3: WR2,CB2,WC,M.| Third progression was to WR2 who was well covered by CB2 and Medium depth.|
|4: RB2,_,WO,L.| Fourth progression was to RB2 who was wide open at Long depth.|

## PR = Pass Result
Indicates the result of the pass.
* I = Incomplete Pass
* C = Completed Pass

## Px = Pass Result Extra Detail (hidden by default)
Provides more detail about the pass result.
* Bhd = Pass was thrown behind the intended target
* Drp = Pass was dropped by the intended target
* KnD = Pass was knocked down by the defense
* Int = Pass was intercepted
* OoB = Pass was thrown out of bounds by the QB
* Ovr = Pass was overthrown
* Spike = QB spiked the ball to stop the clock

## Sck = QB Sack?
Indicates if the QB was sacked on the play. If yes, then you will see a "Y" in this column.

## Pen = Penalty?
Indicates if a penalty was called on the play, and if so, which type of penalty was called.

## TO = Turnover?
Indicates if there was a turnover on the play.
* Int = Interception
* Fum = Fumble

## TD = Touchdown?
Indicates if a touchdown was scored on the play.

## YG = Yards Gained
Indicates how many yards were gained on the play. A negative number means the play lost yards and a positive number means the play gained yards.

## YPEN = Penalty Yards (hidden by default)
Indicates how many penalty yards were assessed on the play.

## OPM = Offensive Play Maker
Indicates which offensive player made the play (e.g. who made the run or the catch).

## DPM = Defensive Play Maker
Indicates which defensive made the play (e.g. who made the tackle).

## PBP = Play By Play (hidden by default)
Shows the full play by play text for the given play.

## H = Home Team Score (hidden by default)
Indicates how many points the home team has scored.

## A = Away Team Score (hidden by default)
Indicates how many points the away team has scored.

## Scr = Score Differential
Indicates the score differential for the team that is currently on offense. If the score differential is negative, then the offensive team is losing by that many points. If the score is positive, then the offensive team is winning by that many points.