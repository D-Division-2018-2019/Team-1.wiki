# PROBLEM DEFINATION
Design a movable Robotic ant that keep working for long time.It should be move automatically (wireless)and typically look like an Ant.The robot size should be of 10cm. In length and 5cm. In breadth.The cost of making should not cross Rs.4,000/-.The weight of the robot is around 500gm. It should be able to move in different directions. It must move automatically with the battery.The ant must contain tilting antenna.

# List the input, output of the system and represent black box model.
|  SL.NO |    INPUTS                |       OUTPUT           |
|--------|--------------------------|------------------------|
| 1      |Switch on\off             |Starts\Stops working    |
| 2      |Battery                   |Body movement           |
| 3      |Sencer              |Antenna movement        |


![screenshot 13](https://user-images.githubusercontent.com/42562641/45229254-fce4b480-b2e2-11e8-8543-aa87de573dbe.png)

# USE CASE DIAGRAM TO REPRESENT THE ABOVE SYSTEM.

![screenshot 34](https://user-images.githubusercontent.com/42562641/45250644-01e24c00-b355-11e8-997a-deb0d66e1e14.png)

# List the tasks (actions performed by the user) associated with each of the functions.

**1.Switch on/off:**

|Sl.no   | User                      |System                 |
|--------|---------------------------|-----------------------|
|1       |Switch on button           |Energy flows           |
|        |                              |Starts working      |
|2       |Switch off button          |Stops working          |

**2. Movement:**

|Sl.no   | User                      |System                 |
|--------|---------------------------|-----------------------|
|1       |Gives signal to move left  |Moves left             |
|2       |Gives signal to move forward|Moves forward|
|3|Gives signal to move right        |Moves right|

**3.Pick and place the objects:**

|Sl.no   | User                      |System                 |
|--------|---------------------------|-----------------------|
|1|Instruct to pick|Picks the object|
|2|Instruct to keep |Keeps the object|

**4. Replacement of battery:**

|Sl.no   | User                      |System                 |
|--------|---------------------------|-----------------------|
|1|Remove old battery              |           |
|2|Replace new battery            |Starts working |

# The glass box representation of the system in terms of functional blocks.

![screenshot 32](https://user-images.githubusercontent.com/42562641/45250464-5edc0300-b351-11e8-9308-2ed52b933714.png)



# MORPHOLOGICAL CHART by exploring the other alternative means of achieving the function.

|FUNCTIONS    | MEAN 1 | MEAN 2|MEAN 3|
|--------------|----------|------------|---------------|
|1.Movement|Wheel|legs|scrolling|
|2.Object lifting|From jaws     |From antenna             |Form claws        |
|3.Tilting antenna|Crank rocker|Double crank|Double rocker|
|4.Direction|left |Right|Forward|
|5.Accept the signal|Remote|Bluetooth| Wi-Fi|
|6.Indication to start|Light|Sound|Vibration|
|7.Motion |six legged mechanism |Wheel mechanism |Linkage mechanism |





