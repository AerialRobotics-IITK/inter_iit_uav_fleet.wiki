# Location Estimation
 Once the object detection algorithm produces a vector containing all the data of valid objects, the height data from the LiDaR sensor and the camera model is used to calculate matrices that transform coordinates from the image frame into the camera frame, then into the MAV frame and finally into the global frame. These coordinates are then relayed  to the ground station for map generation and also relayed to the other MAVs.

![](https://i.imgur.com/2JE1fACm.png "With estimated pose of camera")