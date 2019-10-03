# Conceptual Design 
## Formulation of the problem definition by listing objectives, constraints, and functions.

Design a machine to crush plastic and paper cups, which is safe, easy to use and portable.It should be rugged enough to work for long hours. It should crush multiple cups at a time, and take minimum time to crush each cup. Cost shouldn't exceed Rs.5000. It should detect a cup to start the machine Also ensure a container to store the crushed cups.It should be able to guide the user.

|Input|Output|
|--|--|
|Energy:Electricity|Energy:Sound|
|Material:Plastic or Paper Cups|Material:Crushed Plastic or Paper Cups|
|Data:Instructions |Data:Alert|

## Black Box Representation

![](https://user-images.githubusercontent.com/54404469/64915519-85afef00-d786-11e9-98a6-91fd0ef046f2.png)

Functions of Cup Crushing Machine

1. Sensing a Cup.
2. Crushing The Cup.
3. Alerting the User
4. Dispensing the Cup.

## Function Tree

![](https://user-images.githubusercontent.com/54404469/64915932-21922880-d790-11e9-9c80-023b0f86a29e.png)

## Glass Box Representation

![](https://user-images.githubusercontent.com/54404469/64916079-9155e280-d793-11e9-9474-c9ae80e65b12.png)

## Morphological Chart

|Function|Mean1|Mean2|Mean3|
|--|--|--|--|
|1.Cup Sensing|Ultrasonic sensor|IR Sensor|Laser Sensor|
|2.Crushing Cups|Shredding Machine|Roller|Protruding Spikes| 
|3.Alerting The User|Voice Alert|Digital Screen|Beep|
|4.Dispensing Cups|Box Storage|Hinge-Type Direct Output| 

## Generated Designs
### Design 1:
![](https://user-images.githubusercontent.com/54404469/66107867-ed679600-e5de-11e9-919c-3ad931214eae.jpg)

### Design 2:
![](https://user-images.githubusercontent.com/54404469/66108476-4ab01700-e5e0-11e9-9dc7-681936c1de72.jpg)

### Design 3
![](https://user-images.githubusercontent.com/54404469/66108545-73d0a780-e5e0-11e9-943c-7f7459cc1a42.jpg)

### Design 4
![](https://user-images.githubusercontent.com/54404469/66108592-88ad3b00-e5e0-11e9-926d-fd576621125d.jpg)