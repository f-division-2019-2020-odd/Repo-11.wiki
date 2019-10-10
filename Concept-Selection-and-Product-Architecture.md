# Concept Selection and Product Architecture

## Identified Objectives

* Safety
* Ease of Usage 
* Automatic
* Portable
* Rugged for Excess Usage

## Weightage to Stated Objectives

|Objective|Weightage|
|--|--|
|Safety|5|
|Ease of Usage|4|
|Automatic|3|
|Portable|2|
|Rugged for Excess Use|1|

## Pugh Chart

|Objective|Design1|Design2|Design3|Design4|
|--|--|--|--|--|
|Safety|0|DATUM|0|+|
|Ease of Usage|0|DATUM|-|0|
|Automatic|-|DATUM|-|+|
|Portable|+|DATUM|-|0|
|Rugged for Excess Use|-|DATUM|-|+|
|+ Scores|1|0|0|3|
|- Scores|2|0|4|0|
|Total|-1|0|-4|3|

## Concept Selected:
### Design 4:
![](https://user-images.githubusercontent.com/54404469/66538681-13db8300-eb43-11e9-9e52-d715fbe824a8.png)

## Justifications
|Design No.|Objective|Score Given|Justification|
|--|--|--|--|
|1|Safety|0|No possible contact with Blades makes it Safe to Use. Also Cups directly reach Blades due to Gravity.|
| |Ease of Usage|0|Direct Insertion of Cup into Blades due to gravity also makes it Easy to use.|
| |Automatic|-|Cup may not get completely crushed. May partially get back to original shape.|
| |Portable|+|Provision of wheel makes it Portable. Also the size of the machine for components used is small.|
| |Rugged for Excess use|-|Cups may get stuck inside the machine and not get crushed, due to less friction and least contact area between the blades and cup.|
|2|Safety|D||
| |Ease of Usage|D||
| |Automatic|D||
| |Portable|D||
| |Rugged for Excess use|D||
|3|Safety|0|No possible contact with Roller makes it Safe to Use. Also Cups directly reach Roller due to Gravity.|
| |Ease of Usage|-|Uncrushed Cups would make things difficult for user, as he'll have to constantly open up the machine to remove stuck cups.|
| |Automatic|-|Cup may not get completely crushed. May partially get back to original shape. Also roller provides lesser contact area with cups for pulling them into crushing.|
| |Portable|-|No portability feature such as wheels, as provided in other designs.|
| |Rugged for Excess use|-|Cups may get stuck inside the machine and not get crushed, due to less friction and least contact area between the roller and cups. This leads to stacking of cups near roller or just above storage space.|
|4|Safety|+|No spikes used, No concern of safety.|
| |Ease of Usage|0|Direct Insertion of Cup into Blades due to gravity also makes it Easy to use.|
| |Automatic|+|Cups get fully crushed, unlike other designs. Also use of |
| |Portable|0|Components used are similar in weight compared to DATUM model.|
| |Rugged for Excess use|+|Cups wont get stuck in protruding holes, unlike DATUM model.|

## Clustering of sub-function and functions in to sub system
### Glass box
![](https://user-images.githubusercontent.com/54404469/66172507-95c23c80-e669-11e9-8b10-76cb5c1243c8.png)
### Function tree
![](https://user-images.githubusercontent.com/54404469/66172539-aecaed80-e669-11e9-9e76-9302be780de6.png)
## Identified Sub-Systems
|S.No|Sub-System|
|--|--|
|1.|Initialisor(Sensor+Beep)|
|2.|Cup Crusher(Crusher Block+Shredder Blade)|
|3.|Termination(Beep+Timer+Sensor)|
## Sub-System interaction
Interaction details

* Material interactions: Solid. No change in the state from one subsystem to other.

* Energy interactions: Electric energy converted to mechanical energy. Rotational motion of the motor is converted into transnational motion in the piston.

* Data interactions: Signals such as a beep to indicate Start/End of crushing process and for indicating ful storage in Storage Box.

* Spatial interactions: Geometrical dimensions, proper working of the model, tolerance to harsh conditions.

### Initialisor
|Interaction|Sense a Cup|Alert Initialisation|
|--|--|--|
|Energy|Yes|Yes|
|Data|Yes|Yes|
|Material|Yes|No|
|Spatial|Yes|Yes|
### Cup Crusher
|Interaction|Crushing Cup|Cup Movement|
|--|--|--|
|Energy|Yes|No|
|Data|No|No|
|Material|Yes|Yes|
|Spatial|Yes|Yes|
### Termination
|Interaction|Sense No Activity|Alert Termination|Shut Down Machine|Alert Full Storage|
|--|--|--|--|--|
|Energy|Yes|Yes|Yes|Yes|
|Data|Yes|Yes|Yes|Yes|
|Material|No|No|Yes|Yes|
|Spatial|Yes|Yes|Yes|