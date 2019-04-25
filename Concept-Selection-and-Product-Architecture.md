# Weights assigned to prioritized objectives:

|Sl.No|Objectives|Score|
|----|----------|------|
|1|Affordable|9|
|2|User friendly|8|
|3|Rugged|7|
|4|Aesthetically Pleasing |5|

# Pugh Chart:
|Objectives|Weightage|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
|--------|-------|-------|-------|------|------|
|Affordable|9|++|Datum|+|--|
|User friendly|8|+|Datum|+|+|
|Rugged|7|++|Datum|-|-|
|Aesthetically Pleasing|5|++|Datum|-|++|
||+ Score|50|--|17|18|
||- Score|0|--|-12|-25|
||Total|50|--|5|-7|

**3. Justification of Pugh chart**

 |design no.|objective|score given|justification|
|---------|---------|---------|---------|
|1|Affordable|++| as there is no complexity  in the parts of the bot so it will cost less   |
||User friendly|+|the bot moves and activates as per the needs of user|
||Rugged|++|the  basement is stable and can move over the uneven surfaces so the bot can withstand forces exerted on it|
||Aesthetically Pleasing|++|the outer appearance of the bot is good looking |
|2|Affordable|| |
||User friendly|||
||Rugged|||
||Aesthetically Pleasing|||
|3|Affordable|+| the 2 arms of the bot is unique and these increases the expenses to some extent |
||User friendly|+|as per the instructions the bot does the work|
||Rugged|-| 2 arms of the bot are not stable and has a low chances of controlling the stress on it |
||Aesthetically Pleasing|-|the bot with protruding arms doesn't look good|
|4|Affordable|--|the bot has to withstand the stress on so it has to be made with a proper material needs a lot of financial assistance and the motors in the arm would cost a lot |
||User friendly|+|as per the instructions of the user the bot does work|
||Rugged|-|the bot having 1 protruding arm which is long makes the bot unstable in the field and the arm has to bear a lots of stress|
||Aesthetically Pleasing|++|the bot having a siren is looking like a bot with head which is good looking|



# Selected Design:
The best Design for our project is **Design 1**.
![correct](https://user-images.githubusercontent.com/46970931/54072049-5f6f3b00-429b-11e9-84d8-9a10b3ebfc00.jpeg)


It meets all the requirements as expected by the client. 


**5. Clustering of sub-function and functions in to sub system in glass box/function tree.**

**6. Identified list of subsystems**

## 7. Functional tree Vs Component hierarchy

![](https://github.com/h-division-2018-2019-even/Repo-13/blob/master/compo%20hirarchy.PNG)

## 8.System Interaction details table(for all the subsystems)

### Glass Box Representation:-

**For clustering the function and Sub-Function to Generate Sub System List**

![](https://github.com/h-division-2018-2019-even/Repo-13/blob/master/GlassN.PNG)


### Identified Sub System List:-

|Sl.No| Sub System Name |
|----|-----|
|1|Locomotion|
|2|Collection|
|3|Storage|
### Function Tree:-

![](https://github.com/h-division-2018-2019-even/Repo-13/blob/master/function%20tree%201.jpg)

### Interaction Details:

**Material Interactions**:- Solids, Liquids, and Gases flow from one sub system to next.

**Energy Interactions**:- Energy that must be transmitted or shielded between sub systems.

**Data Interactions**:- Signals (tactile,acoustics, electrical, visual, etc.) that must be processed from one Sub system to the next.

**Spatial Interaction** Geometric dimensions, degree of freedom, tolerances and Constraints that must be maintained between the sub system.

 
### Sub System 1:- Locomotion

|1|Collection|Storage|
|---|:---:|:---:|
|Energy Interaction|1|0|
|Data Interaction|1|1|
|Material Interaction|1|0|
|Spatial Interaction|1|1|

**Explanation:-** 

* Energy Interaction to collection:-To collect material,Arm movement,sensors,motors require energy from the battery.

* Data Interaction To Collection:-To collect sand (which involves the movement of the parts like wheels to move towards the target) we require the data from the user.

* Material interaction: as our bot has to collect the sand or gravel the bot has to interact with sand .

* Spatial Interaction:our system is stable due to the arrangement of the locomotive system  

### Sub System 2:- Collection

|2|Locomotion |Storage|
|---|:---:|:---:|
|Energy Interaction|1|1|
|Data Interaction|1|1|
|Material Interaction|0|1|
|Spatial Interaction|1|1|

**Explanation:-**

* Energy Interaction to Collection : the system has to move and collect the sand(that involves the movement of the arms that require motors) and it stores the material(the involves the movement of the arm) so energy is needed .

* Data Interaction to Collection : as per the instructions of the user bot moves , collect and dumps.

* Material Interaction to Collection : to collect the material the bot arm has to interact with sand and dump into the storage system (there is material transfer that is the sand is moved from ground to bot's picker ).

* Spatial Interaction to Collection: The material is collected in a storage which involves spatial interaction.
 
### Sub System 3:- Storage

|3|Locomotion|Collection|
|---|:---:|:---:|
|Energy Interaction|1|1|
|Data Interaction|1|1|
|Material Interaction|0|1|
|Spatial Interaction|1|1|

**Explanation:-**

* Energy Interaction to Storage : When the bot is moving it needs energy to dig and store the soil/material therefore  energy  interaction is involved.

* Data Interaction to Storage : The user needs to give commands as to where and when to excavate so data interaction is also present.

* Material Interaction to Storage :When the bot is moving it needs energy to dig and store the soil/material therefore both energy and material interaction is involved. Energy to dig and store the soil/material therefore both energy and material interaction is involved.

* Spatial Interaction to Storage: The material is collected in a storage which involves spatial interaction.

