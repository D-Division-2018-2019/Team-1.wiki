# TASK 2.1:PROBLEM DEFENATION
Design a movable Robotic ant that keep working for long time.It should be move automatically (wireless)and typically look like an Ant.The robot size should be of 10cm. In length and 5cm. In breadth.The cost of making should not cross Rs.4,000/-.The weight of the robot is around 500gm. It should be able to move in different directions. It must move automatically with the battery.The ant must contain tilting antenna.

# TASK 2.2:List the input, output of the system and represent black box model.
|  SL.NO |    INPUTS                |       OUTPUT           |
|--------|--------------------------|------------------------|
| 1      |Switch on\off             |Starts\Stops working    |
| 2      |Battery                   |Body movement           |
| 3      |Programming               |Antenna movement        |


![screenshot 13](https://user-images.githubusercontent.com/42562641/45229254-fce4b480-b2e2-11e8-8543-aa87de573dbe.png)

# TASK 2.3:List of the functions of the system.
* IT should be movable automatically.
*  It will lift the object.
*  It should have tilting antenna.
*  It should able to move left, right, front and back.

# 2.3.1 List the tasks (actions performed by the user) associated with each of the functions.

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

# 2.3.2 the glass box representation of the system in terms of functional blocks.


![screenshot 16](https://user-images.githubusercontent.com/42562641/45234205-a54e4500-b2f2-11e8-96a5-34ac79b12236.png)


# TASK 2.4: MORPHOLOGICAL CHART by exploring the other alternative means of achieving the function.

|FUNCTIONS    | MEAN 1 | MEAN 2|MEAN 3|
|--------------|----------|------------|---------------|
|1.Movement|Wheel|legs|scrolling|
|2.Object lifting|From bottem     |From side             |   -        |
|3.Tilting antenna|Side by side|Up and down|rotate|
|4.Direction|left |Right|Straight|

# TASK 2.5: USE CASE DIAGRAM TO REPRESENT THE ABOVE SYSTEM.


![screenshot 12](https://user-images.githubusercontent.com/42562641/45235245-e3993380-b2f5-11e8-861b-7e0c79fd006e.png)
