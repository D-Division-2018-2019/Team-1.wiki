# PROBLEM DEFINATION
Design a movable Robotic ant that keep working for long time.It should be move automatically (wireless)and typically look like an Ant.The robot size should be of 10cm. In length and 5cm. In breadth.The cost of making should not cross Rs.4,000/-.The weight of the robot is around 500gm. It should be able to move in different directions. It must move automatically with the battery.The ant must contain tilting antenna.

# List the input, output of the system and represent black box model.
|  SL.NO |    INPUTS                |       OUTPUT           |
|--------|--------------------------|------------------------|
| 1      |Switch on\off             |Starts\Stops working    |
| 2      |Battery                   |Body movement           |
| 3      |Sensor              |Antenna movement        |

![screenshot 46](https://user-images.githubusercontent.com/42562641/45316619-358bc480-b555-11e8-8fdd-b9ba6b43caae.png)


# USE CASE DIAGRAM TO REPRESENT THE ABOVE SYSTEM.

![screenshot 36](https://user-images.githubusercontent.com/42562641/45307312-5a277280-b53c-11e8-805e-c553c89b2c30.png)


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

![screenshot 12](https://user-images.githubusercontent.com/42562641/45313896-c9599280-b54d-11e8-901b-79d53fdf663c.png)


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

# GLASS BOX CLUSTERING

![screenshot 44](https://user-images.githubusercontent.com/42562641/45315566-5f8fb780-b552-11e8-81aa-260e7e635dd9.png)


# Phase 2: CONCEPTUAL DESIGN

**1.DESIGN IDEA-1**

![design 1](https://user-images.githubusercontent.com/42562641/46226056-b2ea6e00-c378-11e8-9d23-2f1aba94aec9.jpg)
* It includes battery for movement.
* Motion by wheels.
* It has big jaws.
* Movable in plane surface.


**2.DESIGN IDEA-2**
![design 2](https://user-images.githubusercontent.com/42562641/46226066-baaa1280-c378-11e8-8804-1f3c2988070f.jpg)

* Ant could be able to move with the help legs and wheel.
* with the help of battery energy will be flow.
* Movement in plane surface.

**3.DESIGN IDEA-3**
![20180928_221124](https://user-images.githubusercontent.com/42562641/46225580-59ce0a80-c377-11e8-933a-3048da0ac25f.jpg)


* It includes roller belt for motion.
* Segmented jaws.
* Energy supply through battery.

**4.DESIGN IDEA-4**

![img-20180928-wa0030](https://user-images.githubusercontent.com/42562641/46226082-c990c500-c378-11e8-9119-7c9af9375bc3.jpg)
* Battery inserted ant.
* Automated movement.
* Can lift the weight.
* Movement in any kind of surface.
* Movement with the help of legs.




