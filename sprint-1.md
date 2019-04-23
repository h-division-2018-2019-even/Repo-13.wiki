**subsystem1:locomotion**
# fabrication plan
 1. building the base with the help of acrylic sheet 
 2. drilling the holes through the base so that it can be attached to metal and container 
 3. attaching 60 rpm DC Motors and dummy shafts to the metal clamps 
 4. making the relevant connections to the base that would support the locomotion of the bot 
## interaction aspect details 
 1.material interaction :

 2.data interaction:

 3.energy interaction:
 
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
