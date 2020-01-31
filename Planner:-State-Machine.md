As per the problem statement, the tasks that each MAV must perform can be categorized as follows:
- autonomously take off
- explore the field and detect the objects of interest, relay their coordinates back to the ground station
- return to landing zone once 4 objects have been detected collectively
- autonomously land

Each of these tasks is separated into different states of a Finite State Machine. An intermediate Hover state is added in order to have safe transitions. The State Machine has been implemented as per the following state transition diagram, using the Boost MSM Libraries. 

![State Transition Diagram](https://i.imgur.com/7vsHNvz.jpg "State Transition Diagram")

A brief description of the states and submodules follows:

## States

### Rest
The MAV is in a state of rest - disarmed and on the ground. This is the initial and final state of the MAV.

### Hover

### Exploring

### ReachLZ

## Submodules

### Autonomous Takeoff and Landing

### Object Detection

### Location Estimation

### 
