#  What is automatic bottle capping machine?
Capping machines are used in packaging industries ,used for capping beverage bottles( plastic bottles).Capping machines are used to cap bottles filled with material(beverages).The assembly consists of a conveyer that pushes empty bottles towards the filling head where the bottles are filled ,and then the bottles are pushed in a circulating disc, which brings the the bottles to the capping station that places a cap on the bottle.The bottle that reaches the cap turning station which is a motorized arrangement responsible for spinning and tightening the cap on bottles. After this step, the assembly pushes the bottle over to the next point where it is rolled down the system as a finished product. We use a PLC based system to control the entire system working using sensors and motorized assembly.[1]

## WHAT MAKES THEM AUTOMATIC?
The terms semi-automatic and automatic can often mean different things to different people .In the packaging industry,as well as vary in meaning from machine to machine.As a general rule,a semi-automatic packaging machine will require operator interaction with each cycle run.In other words,for every bottle filled,or every container capped,the operator will play some part.Automatic machinery, on the other hand,will not require human assistance with every bottle,cap,labour or other component of packaging.This is not to say some human interaction will not be a required,but it will not be required with every cycle.As an example,we will look at automatic capping machinery and what actually defines it as "automatic".

Automatic cappers can be manufactured in many different ways,with the type of closure being used the main factor in building the machine.From spindle cappers to chuck capping machines to bar top corkers and more,one major factor turns a bottle capper from semi-automatic to automatic-the cap delivery system.The key to capping bottles without continuous human assistance is making the caps or closures available to the bottles as they enter the capping area. Of course,power conveyors to move the containers and the tightening or closing device also play a factor, but without delivering caps to the containers absent human assistance no capping machine could truly be automatic. [2]




|PARTS USED|
|--|
|Piston|
|Pneumatic fittings|
|Brackets|
|Supporting frames|
|AB PLC|
|Pneumatic Actuators|
|Pneumatic valves|
|Mounts|
|Conveyer|
|Pneumatic Pipes|
|DC Motors|
|Joints|
|Ladder Logic|

Link to video:
https://youtu.be/JdXzMI1PXcs

### IMAGE

![](https://github.com/C-Division-2019-2020-Odd/Repo-03/blob/master/cap-placing-capping-chute.jpg?raw=true)

### CODE FOR BOTTLE CAPPING MACHINE

// Automatic bottle filling machine code by 

//Engr. Usman Ahmad

//Easy HomeMade Projects

#include <Wire.h> 

#include <LiquidCrystal_I2C.h>

// Set the LCD address to 0x27 for a 16 chars and 2 line display
LiquidCrystal_I2C lcd(0x27, 16, 2);

const int stepPin = 3; 

const int dirPin = 4;

int buttonPin;

int r;

int buzzer = 10;

int m = 8; 
 
void setup() 

{

  buttonPin = 11;//whatever pin your button is plugged into

  r = 12; 

  pinMode(buttonPin, INPUT_PULLUP);

  pinMode(r, INPUT);


  // initialize the LCD

  lcd.begin();

  // Turn on the blacklight and print a message.

  lcd.backlight();

  lcd.clear();

  lcd.setCursor(2,0); // column, row

  lcd.print("Press Start"); 
  
  // Sets the two pins as Outputs

  pinMode(stepPin,OUTPUT); 

  pinMode(dirPin,OUTPUT);

  pinMode(m,OUTPUT);

  
    while(digitalRead(r) == LOW) 

  {

  digitalWrite(dirPin,LOW); // Enables the motor to move in a particular direction
  // Makes 200 pulses for making one full cycle rotation

  for(int x = 0; x < 400; x++) 

    digitalWrite(stepPin,HIGH); 

    delayMicroseconds(2000); 

    digitalWrite(stepPin,LOW); 

    delayMicroseconds(2000);

    
 if(digitalRead(r) == HIGH)

 break;
  
}

}
void loop()

{

  //check button pressed, if so enter program condition (inside if statement)

  if(digitalRead(buttonPin) == HIGH) //functions based off of button pulling input pin LOW

{
  tone(buzzer, 800);

  delay(1000);

  noTone(buzzer);
 
 lcd.clear();

  lcd.setCursor(0,0); // column, row

  lcd.print("Start Filling");
  

  {
  
  delay(500);

  lcd.setCursor(2,1); // column, row

  lcd.print("Bottle 1/6");

  digitalWrite(m,HIGH);

  delay(1850);

  digitalWrite(m,LOW);

  delay(1000); // One second delay

  tone(buzzer, 1000);

  delay(200);

  noTone(buzzer);

  }

  {
     digitalWrite(dirPin,HIGH); // Enables the motor to move in a particular direction
  // Makes 200 pulses for making one full cycle rotation

  for(int x = 0; x < 100; x++)
 {
    digitalWrite(stepPin,HIGH); 

    delayMicroseconds(2000); 

    digitalWrite(stepPin,LOW);
 
    delayMicroseconds(2000); 

  }
  delay(500);

  lcd.setCursor(2,1); // column, row

  lcd.print("Bottle 2/6");

  digitalWrite(m,HIGH);

  delay(1850);

  digitalWrite(m,LOW);
 
 delay(1000); // One second delay
  tone(buzzer, 1000);

  delay(200);

  noTone(buzzer);

  }

  {
     digitalWrite(dirPin,HIGH); // Enables the motor to move in a particular direction
  // Makes 200 pulses for making one full cycle rotation

  for(int x = 0; x < 100; x++)
 {
    digitalWrite(stepPin,HIGH); 

    delayMicroseconds(2000);
 
    digitalWrite(stepPin,LOW); 

    delayMicroseconds(2000);
 
  }

  delay(500);

  lcd.setCursor(2,1); // column, row

  lcd.print("Bottle 3/6");

  digitalWrite(m,HIGH);

  delay(1850);

  digitalWrite(m,LOW);

  delay(1000); // One second delay

  tone(buzzer, 1000);

  delay(200);

  noTone(buzzer);

  }

  {
     digitalWrite(dirPin,HIGH); // Enables the motor to move in a particular direction
  // Makes 200 pulses for making one full cycle rotation

  for(int x = 0; x < 100; x++)
 {
    digitalWrite(stepPin,HIGH); 

    delayMicroseconds(2000);
 
    digitalWrite(stepPin,LOW);
 
    delayMicroseconds(2000);
 
  }

  delay(500);

  lcd.setCursor(2,1); // column, row

  lcd.print("Bottle 4/6");

  digitalWrite(m,HIGH);

  delay(1850);

  digitalWrite(m,LOW);

  delay(1000); // One second delay

  tone(buzzer, 1000);

  delay(200);

  noTone(buzzer);

  }

  {
     digitalWrite(dirPin,HIGH); // Enables the motor to move in a particular direction
  // Makes 200 pulses for making one full cycle rotation

  for(int x = 0; x < 100; x++)
 {
    digitalWrite(stepPin,HIGH); 

    delayMicroseconds(2000);
 
    digitalWrite(stepPin,LOW); 

    delayMicroseconds(2000);
 
  }

  delay(500);

  lcd.setCursor(2,1); // column, row

  lcd.print("Bottle 5/6");

  digitalWrite(m,HIGH);

  delay(1850);

  digitalWrite(m,LOW);

  delay(1000); // One second delay

  tone(buzzer, 1000);

  delay(200);

  noTone(buzzer);

  }

  {
     digitalWrite(dirPin,HIGH); // Enables the motor to move in a particular direction
  // Makes 200 pulses for making one full cycle rotation

  for(int x = 0; x < 100; x++)
 {
    digitalWrite(stepPin,HIGH);
 
    delayMicroseconds(2000); 

    digitalWrite(stepPin,LOW);
 
    delayMicroseconds(2000); 

  }

  delay(500);

  lcd.setCursor(2,1); // column, row

  lcd.print("Bottle 6/6");

  digitalWrite(m,HIGH);

  delay(1850);

  digitalWrite(m,LOW);

  delay(1000); // One second delay

  }
  
   lcd.clear();

  lcd.setCursor(0,0); // column, row

  lcd.print("Job Done! Place");

  lcd.setCursor(2,1); // column, row

  lcd.print("New Bottles");

  tone(buzzer, 1500);

  delay(300);

  noTone(buzzer);

  delay(100);

  tone(buzzer, 1500);

  delay(300); 

  noTone(buzzer);

  delay(100);

  tone(buzzer, 1500);

  delay(300);

  noTone(buzzer);

  delay(100);

  tone(buzzer, 1500);

  delay(300);

  noTone(buzzer);

  delay(100);

  tone(buzzer, 1500);

  delay(300);

  noTone(buzzer);

  delay(100);


}}
[4]

### REFERENCES:
1.Nevon Projects link: http://nevonprojects.com

2.https://www.liquidpackagingsolution.com/product/capping-machines-and-sealing-equipment/capping-machines---spindle cappers/automatic-capping-machine---spindle-capper

3.Link to Code:http://www.mediafire.com/file/su185v6wuari7ab/Bottle_filling_Machine_code.txt/file#!

4.Link to Image: https://www.google.com/imgres?imgurl=http%3A%2F%2Fwww.fillingmachinesindia.com%2Fcap-placing-capping-chute.jpg&imgrefurl=http%3A%2F%2Fwww.fillingmachinesindia.com%2Fcapping-machine-automatic.html&docid=LEYfm7Y1CMiMIM&tbnid=8w5GfJTQV7l3GM%3A&vet=12ahUKEwiSt8u23aDkAhXK7HMBHfe5CF04ZBAzKEAwQHoECAEQYw..i&w=300&h=225&bih=657&biw=1366&q=bottle%20capping%20machine%20&ved=2ahUKEwiSt8u23aDkAhXK7HMBHfe5CF04ZBAzKEAwQHoECAEQYw&iact=mrc&uact=8

5.Link to Block Diagram:https://nevonprojects.com/wp-content/uploads/2018/08/Automatic-Bottle-Filling-Capping-Machine-Using-PLC.jpg