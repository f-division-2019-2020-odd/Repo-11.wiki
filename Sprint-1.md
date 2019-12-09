#  Sub System-
  Crushing Part

# Fabrication plan-
 Dc motor
 Foam sheet is used for crushing
 Rack and Pinion

# Interaction Aspects Of Details-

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

 

# Functionality Plans-

