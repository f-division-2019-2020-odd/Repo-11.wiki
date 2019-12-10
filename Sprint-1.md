#  Sub System-

  Crushing Part

# Fabrication plan-

 Dc motor

 Foam sheet is used for crushing

 Rack and Pinion

# Interaction Aspects Of Details- 


### Cup Crusher
|Interaction|Crushing Cup|Cup Movement|
|--|--|--|
|Energy|Yes|No|
|Data|No|No|
|Material|Yes|Yes|
|Spatial|Yes|No|
* Crushing Cup:To Start crushing the energy is needed so energy interaction involved to run the crushing process.Data interactions are involved for transmitting the signals.Material and Spacial interactions are involved during Crushing process.
* Cup Movement:Movement of cup from insertion tube to crushing points and then crushed cups to storage involves material interaction.

# Program-
void setup() {

  pinMode(11, OUTPUT);

  pinMode(12, OUTPUT);

  Serial.begin(9600);

  // put your setup code here, to run once:

}

void loop() {

  digitalWrite(11, LOW);

  digitalWrite(12, HIGH);

  delay(2800);

  digitalWrite(11, HIGH);

  digitalWrite(12, LOW);

  delay(2800);

  // put your main code here, to run repeatedly:

}

# Subsystem Photos-

 ![image 1](https://github.com/f-division-2019-2020-odd/Repo-11/blob/master/WhatsApp%20Image%202019-12-09%20at%207.29.48%20PM.jpeg)

![image 2](https://github.com/f-division-2019-2020-odd/Repo-11/blob/master/WhatsApp%20Image%202019-12-02%20at%204.30.36%20PM.jpeg?raw=true)


