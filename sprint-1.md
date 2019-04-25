# subsystem1:locomotion
# fabrication plan
 1. building the base with the help of acrylic sheet 
 2. drilling the holes through the base so that it can be attached to metal and container 
 3. attaching 60 rpm DC Motors and dummy shafts to the metal clamps 
 4. making the relevant connections to the base that would support the locomotion of the bot 
## interaction aspect details 
1.data interaction:
the Program from Arduino IDE sent to  Arduino Mega 2560 with the help of MIT app signals are sent  to Bluetooth .From
Bluetooth the instruction are sent to Arduino Mega 2560 then Arduino Mega 2560 runs the program as per the  need of the user.

 2.material interaction :
    as our bot has to collect the sand or gravel the bot has to interact with sand so as the bot has to interact with sand it has to have interaction with Components and Base structure acrylic sheet (), Arduino Mega 2560, 2 channel relays(2), 2 DC Motors(60 rpm), Jumper Wires for connection, Bread Board, Bluetooth Module. 

 3.energy interaction:
  with the help of 12 V battery power is supplied to two 60 rpm DC motors and 9V supply from battery is given to Arduino.

 4 Spatial Interaction:
  our system is stable due to the arrangement of the locomotive system
 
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
float getdistance() { float duration,distance; digitalWrite(trigpin,LOW); delayMicroseconds(2);
digitalWrite(trigpin,HIGH); delayMicroseconds(10); digitalWrite(trigpin,LOW);

duration=pulseIn(echopin,HIGH); distance=duration*0.017; return distance; }

### subsystem photo 
![WhatsApp Image 2019-04-25 at 13 55 10](https://user-images.githubusercontent.com/46970931/56721418-78a44c00-6762-11e9-9ead-7d399aa3a517.jpeg)
