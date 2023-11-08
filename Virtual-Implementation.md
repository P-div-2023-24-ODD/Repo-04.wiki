# **VIRTUAL IMPLEMENTATION**

## **2D Models**


## **3D Models**


## **Flow Chart**


## **Program**


#include<Servo.h>

#include<Stepper.h>

Servo rightpaddle;

Servo leftpaddle;

const int rightbutton=1;

const int leftbutton=2;

const int IR=9;

const int SPR=2038;

const int LED=13;

Stepper mystepper=Stepper(SPR,5,6,7,8);

void setup()

{

 pinMode(rightbutton,INPUT);

 pinMode(IR,INPUT);

 pinMode(LED_BUILTIN,OUTPUT);

 rightpaddle.attach(3);

 leftpaddle.attach(4);

}

void loop()

{

  //paddle section

 if(digitalRead(rightbutton)==HIGH)

 {

  rightpaddle.write(45);

 }

 else

 {

  rightpaddle.write(0);

 }

 if(digitalRead(leftbutton)==HIGH)

 {

  leftpaddle.write(0);

 }

 else

 {

  leftpaddle.write(45);

 }

  //end of paddle section

  //stepper motor section

 mystepper.setSpeed(25);

 mystepper.step(SPR);

  //end of stepper 
  
  //LED blinking when IR sense

 int i=0;

 if(IR==HIGH)

 {

  for(i=0;i<=20;i++)

  {

   digitalWrite(LED_BUILTIN,HIGH);

   delay(200);

  }

 }

 else

 {

  digitalWrite(LED_BUILTIN,LOW);

 }

  //end of LED section

}


## **Circuit Diagram**

![image](https://github.com/P-div-2023-24-ODD/Repo-04/assets/146411380/9fb7cad7-79d4-4a33-9dd3-681b190690e7)

## **Bill of Materials**