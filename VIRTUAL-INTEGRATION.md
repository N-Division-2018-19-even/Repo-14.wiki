##  IMAGE OF ASSEMBLY OF ENTIRE SYSTEM:
![integrated circuit](https://user-images.githubusercontent.com/46953452/56946941-4cfdd900-6b49-11e9-9643-faf7c6ac24c2.jpeg)
##  FLOW CHART OF ENTIRE SYSTEM:
![YCJ](https://user-images.githubusercontent.com/46954034/57351805-db451100-7180-11e9-8fa4-8a87528ef5d3.PNG)

##  CIRCUIT DIAGRAM OF ENTIRE SYSTEM:
![circuitintegrated](https://user-images.githubusercontent.com/46953452/56947184-f80e9280-6b49-11e9-9b37-4f7c074c2741.jpeg)
 
## BILL OF MATERIALS OF FULL SUB SYSTEM
![WhatsApp Image 2019-05-08 at 10 46 15 AM](https://user-images.githubusercontent.com/46954034/57351893-26f7ba80-7181-11e9-9b3e-fd4a85484a44.jpeg)
## CODE FOR INTEGRATED CIRCUIT:

 #include <Servo.h>


Servo myservo1;
Servo myservo2;
Servo myservo3;
int pos = 110; 
 
void setup() {
  // put your setup code here, to run once:
  pinMode(8,OUTPUT);
pinMode(9,OUTPUT);
pinMode(10,OUTPUT);
pinMode(11,OUTPUT);
pinMode(22,OUTPUT);
pinMode(24,OUTPUT);
pinMode(2,INPUT);
pinMode(3,INPUT);
pinMode(4,INPUT);

myservo1.attach(5);
myservo1.write(120);
myservo2.attach(6);
myservo2.write(120);
myservo3.attach(7);
myservo3.write(120);
 

}

void loop() {
  // put your main code here, to run repeatedly:
 { while(1)
  {
  digitalWrite(8,HIGH); 
  digitalWrite(9,LOW); 
  digitalWrite(22,LOW); 
  digitalWrite(24,HIGH);
  digitalWrite(11,LOW);
  digitalWrite(10,HIGH);
    delay(1000);

  
   digitalWrite(8,LOW); 
  digitalWrite(9,HIGH);
  digitalWrite(10,LOW);
  digitalWrite(11,HIGH);
  digitalWrite(22,HIGH); 
  digitalWrite(24,LOW);
  delay(1000);

}
 }
{int IR_state=digitalRead (2);

if( digitalRead(2) == 0){
 for (pos = 110; pos <= 160; pos += 1) { // goes from 0 degrees to 180 degrees
    // in steps of 1 degree
    myservo1.write(pos);              // tell servo to go to position in variable 'pos'
    delay(15);                       // waits 15ms for the servo to reach the position
  }
  for (pos = 160; pos >= 110; pos -= 1) { // goes from 180 degrees to 0 degrees
    myservo1.write(pos);              // tell servo to go to position in variable 'pos'
    delay(15);                       // waits 15ms for the servo to reach the position
  }
}
}
{
int IR_state=digitalRead (3);

if( digitalRead(3) == 0){
 for (pos = 110; pos <= 160; pos += 1) { // goes from 0 degrees to 180 degrees
    // in steps of 1 degree
    myservo2.write(pos);              // tell servo to go to position in variable 'pos'
    delay(15);                       // waits 15ms for the servo to reach the position
  }
  for (pos = 160; pos >= 110; pos -= 1) { // goes from 180 degrees to 0 degrees
    myservo2.write(pos);              // tell servo to go to position in variable 'pos'
    delay(15);                       // waits 15ms for the servo to reach the position
  }
}
}
{
int IR_state=digitalRead (4);

if( digitalRead(4) == 0){
 for (pos = 110; pos <= 160; pos += 1) { // goes from 0 degrees to 180 degrees
    // in steps of 1 degree
    myservo3.write(pos);              // tell servo to go to position in variable 'pos'
    delay(15);                       // waits 15ms for the servo to reach the position
  }
  for (pos = 160; pos >= 110; pos -= 1) { // goes from 180 degrees to 0 degrees
    myservo3.write(pos);              // tell servo to go to position in variable 'pos'
    delay(15);                       // waits 15ms for the servo to reach the position
  }
}
}

}

