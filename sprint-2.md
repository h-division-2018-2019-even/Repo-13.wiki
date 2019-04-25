# subsystem2:picking
# fabrication plan
 1. making simple metal sheet into a sharp picker .
 2. taking a hollow rod and drilling two holes and attaching it to the picker 
 3. fixing the 3.5 rpm DC motor to the picker 
 4. soldering the parts so that the picker is rigid 
## interaction aspect details 
 1.material interaction :
  to collect the material the bot picker has to interact with sand (there is material transfer that is the sand is moved from ground to bot's picker ) and electricity passes the components like Metal Sheet, 6 mm Bolt(for shaft) Arduino Mega 2560,  3.5 DC motor, Jumper Wires for connection, Bread Board, Bluetooth Module.

 2.data interaction:
   as per the instruction of the user the picker is moved which involves the Program uploaded on Arduino IDE and App created using MIT Inventor App through which commands the picker to move up and down to store.

 3.energy interaction:
  the system has to move and collect the sand(that involves the movement of the arms that require motors) and it stores the material(the involves the movement of the arm) so with the help of 12 V battery power is supplied to two 60 rpm DC motors and 9V supply from battery is given to Arduino.

 4.Spatial Interaction : The material is collected in a storage which involves spatial interaction as the picker moves up and down showing 2 degree of freedom
### program 
 void lift()
{
  
  Serial.println("Lift");
  digitalWrite(6,LOW);
  digitalWrite(7,HIGH);
}

void drop()
{
  Serial.println("Drop");
  digitalWrite(6,HIGH);
  digitalWrite(7,LOW);
}

void stoppick()
{
  
  Serial.print("Break");
  digitalWrite(6,LOW);
  digitalWrite(7,LOW);
  
}
### photo of the subsystem 
![WhatsApp Image 2019-04-25 at 13 55 34](https://user-images.githubusercontent.com/46970931/56721845-6080fc80-6763-11e9-831d-fa2711d26c5c.jpeg)
