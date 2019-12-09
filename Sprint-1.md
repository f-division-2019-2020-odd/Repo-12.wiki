# **SUB SYSTEM NAME:**   Intake unit
      

## **FABRICATION PLAN:**

The fabrication of this subsystem involves the usage of IR sensor to sense the cup. Four motor clamp. DC motor1 of 30rpm are operated using 2 channel relay with the 12v adapter. Inputs are integrated with arduino mega microcontroller.


## **INTERACTION ASPECT DETAILS:**
 **Data interaction:**    User given data is sent and received  Between IR sensor and microcontroller.	
 
 **Energy interaction:**   Power is supplied to IR sensor through microcontroller and DC motor1 through 12v adapter.


## **PROGRAM:**


void setup() {

  pinMode(5,OUTPUT); //enable pin for conveyor belt motor

  pinMode(6,OUTPUT);

  pinMode(7,INPUT); //sensor input pin

  Serial.begin(9600);

}

void loop()
{
 
 int IR_state=digitalRead(7);
  
Serial.println(IR_state);

 if(IR_state==1)

  {

   digitalWrite(5,LOW);

 digitalWrite(6,LOW); // put your main code here, to run repeatedly:
 
 digitalWrite(8,LOW);

 digitalWrite(9,LOW); // put your main code here, to run repeatedly:
 
  digitalWrite(8,LOW);

 digitalWrite(9,LOW); // put your main code here, to run repeatedly:
 
  }

  }

## **BUILT SUB SYSTEM IMAGE:**

![](https://github.com/f-division-2019-2020-odd/Repo-12/blob/master/convery.jpg?raw=true)
