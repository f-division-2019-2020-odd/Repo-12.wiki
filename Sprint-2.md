# **SUB SYSTEM NAME:**  Crushing unit

## **FABRICATION PLAN:**

The fabrication of this subsystem involves the usage of one rack, one small size pinion and one big size pinion. Slider and ply wood as base for crushing the cup. A DC motor2 of 10rpm to run this rack through pinion for crushing the cup. DC is connected to 12v adapter for power supply and Inputs are integrated with arduino mega microcontroller.


## **INTERACTION ASPECT DETAILS:**

 **Data interaction:** Data is sent to DC to rotate anticlockwise and clockwise two times through two channel relay and 
                       microcontroller.

**Energy interaction:** Power is supplied to DC motor2 of 10rpm through 12v adapter.


## **PROGRAM:**

void setup()

 {

 pinMode(8,OUTPUT); //enable pin for crushing motor

 pinMode(9,OUTPUT);

}

void loop()

{

else if(IR_state==0)
  
{
 
 digitalWrite(5,LOW);

 digitalWrite(6,HIGH); // put your main code here, to run repeatedly:

 delay(5000);

 digitalWrite(5,LOW);

 digitalWrite(6,LOW); // put your main code here, to run repeatedly:

 delay(500);

 digitalWrite(8,HIGH);

 digitalWrite(9,LOW); // put your main code here, to run repeatedly:

 delay(6000);

 digitalWrite(8,LOW);

 digitalWrite(9,HIGH); // put your main code here, to run repeatedly:

 delay(6000);

 digitalWrite(8,LOW);

 digitalWrite(9,LOW); // put your main code here, to run repeatedly:

 delay(500);



 digitalWrite(8,HIGH);

 digitalWrite(9,LOW); // put your main code here, to run repeatedly:

 delay(6000);

 digitalWrite(8,LOW);

 digitalWrite(9,HIGH); // put your main code here, to run repeatedly:

 delay(6000);

 digitalWrite(8,LOW);

 digitalWrite(9,LOW); // put your main code here, to run repeatedly:

 delay(500);

}

}

## **BUILT SUB SYSTEM IMAGE:**

![](https://github.com/f-division-2019-2020-odd/Repo-12/blob/master/crushing%20image.jpg?raw=true)