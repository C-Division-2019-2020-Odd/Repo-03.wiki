#include <Stepper.h>

const float stepperrev=32;

const float gearratio=64;

const  float steprev=stepperrev*gearratio;

int stepsrequired;

Stepper myStepper(stepperrev,9,10,11,12);

void setup()

 {

pinMode(8,HIGH);

  pinMode(2, OUTPUT); //upmotor1c

  pinMode(3, OUTPUT); //upmotor1a

  pinMode(4, OUTPUT); //upmotor2c

  pinMode(5, OUTPUT); //upmotor2a

 pinMode(6,OUTPUT);

  pinMode(7,OUTPUT);

myStepper.setSpeed(100);

}

void loop()
 {

stepsrequired=steprev/4;

 myStepper.step( stepsrequired);

 delay(1000);

digitalWrite(6,LOW);

digitalWrite(7,LOW);

digitalWrite(8,LOW);

digitalWrite(2, HIGH);

  digitalWrite(3, LOW);

  digitalWrite(4, HIGH);

  digitalWrite(5, LOW);

  delay(10000);
  
digitalWrite(6,HIGH);

digitalWrite(7,LOW);

digitalWrite(8,LOW);

digitalWrite(2, LOW);

  digitalWrite(3, LOW);

  digitalWrite(4, LOW);

  digitalWrite(5, LOW);

delay(10000);

digitalWrite(6,LOW);

digitalWrite(7,HIGH);

digitalWrite(8,LOW);

digitalWrite(2, LOW);

  digitalWrite(3, HIGH);

  digitalWrite(4, LOW);

  digitalWrite(5, HIGH);

delay(10000);

digitalWrite(6,LOW);

digitalWrite(7,LOW);

digitalWrite(8,HIGH);

digitalWrite(2, LOW);

  digitalWrite(3, LOW);

  digitalWrite(4, LOW);

  digitalWrite(5, LOW);


delay(10000);



}
