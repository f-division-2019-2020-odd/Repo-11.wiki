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
|Safety|0|DATUM|0|-|
|Ease of Usage|0|DATUM|-|0|
|Automatic|-|DATUM|-|+|
|Portable|+|DATUM|-|-|
|Rugged for Excess Use|-|DATUM|-|-|
|+ Scores|1|0|0|1|
|- Scores|2|0|4|3|
|Total|-1|0|-4|-2|

## Concept Selected:
### Design 2:
![](https://user-images.githubusercontent.com/54404469/66108476-4ab01700-e5e0-11e9-9dc7-681936c1de72.jpg)

## Justifications
|Design No.|Objective|Score Given|Justification|
|--|--|--|--|
|1|Safety|0|No possible contact with Blades makes it Safe to Use. Also Cups directly reach Blades due to Gravity.|
| |Ease of Usage|0|Direct Insertion of Cup into Blades due to gravity also makes it Easy to use.|
| |Automatic|-|Cup may not get completely crushed. May partially get back to original shape.|
| |Portable|+|Provision of wheel makes it Portable. Also the size of the machine for components used is small.|
| |Rugged for Excess use|-|Cups may get stuck inside the machine and not get crushed, due to less friction and least contact area between the blades and cup.|
|2|Safety|0|No possible contact with Spikes makes it Safe to Use. Also Cups directly reach Spikes due to Gravity.|
| |Ease of Usage|0|Direct Insertion of Cup into Blades due to gravity also makes it Easy to use.|
| |Automatic|0|Cup will get fully crushed. Spikes cover more area to completely crush cups. Also a sensor in storage bin indicates when the bin is full. Also the piston-like system converts rotatory motion of DC Motor into translatory motion for crushing cups.|
| |Portable|0|Provision of wheel makes it Portable.|
| |Rugged for Excess use|0|Complete crushing endures cups don't get stuck in the machine, and machine is built strong enough to withstand rough handling.|
|3|Safety|0|No possible contact with Roller makes it Safe to Use. Also Cups directly reach Roller due to Gravity.|
| |Ease of Usage|-|Uncrushed Cups would make things difficult for user, as he'll have to constantly open up the machine to remove stuck cups.|
| |Automatic|-|Cup may not get completely crushed. May partially get back to original shape. Also roller provides lesser contact area with cups for pulling them into crushing.|
| |Portable|-|No portability feature such as wheels, as provided in other designs.|
| |Rugged for Excess use|-|Cups may get stuck inside the machine and not get crushed, due to less friction and least contact area between the roller and cups. This leads to stacking of cups near roller or just above storage space.|
|4|Safety|-|Spikes are closer to user, which may prove harmful to operate.|
| |Ease of Usage|0|Direct Insertion of Cup into Blades due to gravity also makes it Easy to use.|
| |Automatic|+|Cup will get fully crushed. Spikes and Shredder blades cover more area to completely crush cups. Also a sensor in storage bin indicates when the bin is full. Also the piston-like system converts rotatory motion of DC Motor into translatory motion for 1st stage of crushing cups.|
| |Portable|-|Due to use of many equipments, machine becomes heavier than other designs.|
| |Rugged for Excess use|-|Many points for cups to get stuck. Makes it less reliable for excess use|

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
|--|--|--|--|
|Energy|Yes|Yes|Yes|Yes|
|Data|Yes|Yes|Yes|Yes|
|Material|No|No|Yes|Yes|
|Spatial|Yes|Yes|Yes|