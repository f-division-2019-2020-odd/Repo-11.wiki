# Subsystem-

Sensing of and storing of cups

# Fabrication Plan-

An LED is connected to Aurdino Mega to sense the cups

IR sensors are used to detect the inserting of cups and crushing of cups

# Interaction aspects Details-
|Interaction|Sense a Cup|Alert Initialization|
|--|--|--|
|Energy|Yes|No|
|Data|Yes|Yes|
|Material|Yes|No|
|Spatial|No|Yes|
* Sensing a Cup: Involves signal transfer to start the machine. It also has to sense cups which involves material interaction. Energy is required to run the sensor
* Alert Initialization: Sends a beep to indicate initialization, gets signal from sensor(Data Interaction).


| SI.NO | Interaction | Subsystem 1 | Subsystem 2 |
|--------|--------------------------|----------------|-------------|
|   1   |Energy interaction |         |          |
|2|Data interaction|       |        |
|3|Material interaction|  | |
|4|Spatial interaction| | |

# Program-
    void setup(){
    pinMode(9, INPUT);

    pinMode(8, OUTPUT);

    pinMode(10, OUTPUT);

    Serial.begin(9600);
 // put your setup code here, to run once:

}

void loop() {
   int ir=digitalRead(9); 

  if(ir==0)

  {
    digitalWrite(10, HIGH);

    digitalWrite(8, LOW);

  }

  if(ir==1)

  {
    digitalWrite(10, LOW);

    digitalWrite(8, HIGH);

  }
  // put your main code here, to run repeatedly:

}


# Subsystem Photo-

![image 3](https://github.com/f-division-2019-2020-odd/Repo-11/blob/master/WhatsApp%20Image%202019-12-09%20at%2010.47.36%20PM.jpeg

 