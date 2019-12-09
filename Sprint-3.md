# **SUB SYSTEM NAME:**  Despencing unit

## **FABRICATION PLAN:**

The fabrication of this subsystem involves the usage of one rack and pinion, plywood and high density foam sheet are fabricated in order to push the crushed cups into the dispenser with the help of 60rpm DC motor3. This DC motor3 is connected to 12v adapter for power supply and Inputs are integrated with arduino mega microcontroller.

## **INTERACTION ASPECT DETAILS:**

**Data interaction:** Data is sent to DC motor to rotate anticlockwise and clockwise through two channel relay and microcontroller. 

**Energy interaction:** Power is supplied to DC motor3 of 60rpm through 12v adapter.

## **PROGRAM:**

void setup() 

{

 pinMode(3,OUTPUT); //enable pin for pushing motor
 
 pinMode(4,OUTPUT);

}

void loop()

{

digitalWrite(3,HIGH);

 digitalWrite(4,LOW); // put your main code here, to run repeatedly:

 delay(1250);

 digitalWrite(3,LOW);

 digitalWrite(4,HIGH);

 delay(2000);

 digitalWrite(3,LOW);

 digitalWrite(4,LOW);

 delay(1000);

}

## **BUILT SUB SYSTEM IMAGE**

![](https://github.com/f-division-2019-2020-odd/Repo-12/blob/master/pushing%20image.jpg?raw=true)