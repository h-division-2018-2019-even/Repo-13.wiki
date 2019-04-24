# subsystem2:picking
# fabrication plan
 1. making simple metal sheet into a sharp picker .
 2. taking a hollow rod and drilling two holes and attaching it to the picker 
 3. fixing the 3.5 rpm DC motor to the picker 
 4. soldering the parts so that the picker is rigid 
## interaction aspect details 
 1.material interaction :
   
 2.data interaction:
   
 3.energy interaction:
  the system has to move and collect the sand(that involves the movement of the arms that require motors) and it stores the material(the involves the movement of the arm) so with the help of 12 V battery power is supplied to two 60 rpm DC motors and 9V supply from battery is given to Arduino.
### program 
 int trigpin=4;
int echopin=5;

void setup()

{

  pinMode(8,OUTPUT);//RIGHT

  pinMode(9,OUTPUT);

  pinMode(10,OUTPUT);//LEFT

  pinMode(11,OUTPUT);
  
  pinMode(trigpin,OUTPUT);

  pinMode(echopin,INPUT);
  
  Serial.begin(9600);

}

 

void loop()

{
    char data=Serial.read();

  switch(data)

    {

    case '2':
              if(getdistance()>20)
              forward();

      break;

    case '1':
              if(getdistance()>20)
              backward();

      break;

    case '4':
              if(getdistance()>20)
              left();

      break;

    case '3':
              if(getdistance()>20)
              right();

      break;

    default:

      break;

    }
}

void forward()

{

  digitalWrite(8,HIGH);//RIGHT

  digitalWrite(9,LOW);

  digitalWrite(10,LOW);//LEFT

  digitalWrite(11,HIGH);

  delay(500);

  digitalWrite(8,HIGH);

  digitalWrite(9,HIGH);

  digitalWrite(10,HIGH);

  digitalWrite(11,HIGH);

}

void backward()

{

  digitalWrite(8,LOW);//RIGHT

  digitalWrite(9,HIGH);

  digitalWrite(10,HIGH);//LEFT

  digitalWrite(11,LOW);

  delay(500);

  digitalWrite(8,HIGH);

  digitalWrite(9,HIGH);

  digitalWrite(10,HIGH);

  digitalWrite(11,HIGH);

}

void right()

{

  digitalWrite(8,HIGH);//RIGHT

  digitalWrite(9,HIGH);

  digitalWrite(10,HIGH);//LEFT

  digitalWrite(11,LOW);

  delay(500);

  digitalWrite(10,HIGH);

  digitalWrite(11,HIGH);

}

void left()

{

  digitalWrite(8,LOW);//RIGHT

  digitalWrite(9,HIGH);

  digitalWrite(10,HIGH);//LEFT

  digitalWrite(11,HIGH);

  delay(500);

  digitalWrite(8,HIGH);

  digitalWrite(9,HIGH);

}
float getdistance() 
{
  float duration,distance;
  digitalWrite(trigpin,LOW);
  delayMicroseconds(2);

  digitalWrite(trigpin,HIGH);
  delayMicroseconds(10);
  digitalWrite(trigpin,LOW);

  duration=pulseIn(echopin,HIGH);
  distance=duration*0.017;
 return distance;
}
