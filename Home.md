# 

# inter_iit_uav_fleet

This repository contains the codes used to solve the [DRDO SASE's UAV Fleet Challenge](https://gofile.io/?c=FMdeF9), a high prep event held in the Inter-IIT Techmeet 8.0.

## Problem Statement

The problem statement involved developing UAV fleet that can fly outdoors autonomously over a grassy land. The teams were required to spot a target amongst a clutter of different objects spread randomly over the grassy land and subsequently communicate the location of the target to their remaining two drones using swarm technology only.

Some details for the competition were as follows:

- The targets were 5 cuboids of 15cm x 15cm x 15cm of green colour

- Multirotor UAVs are supposed to be developed

- Minimum three and maximum of four UAVs are to be developed

## Detection
### Segmentation
Since the image obtained from the fish-eye camera is distorted, it is passed through an undistort function that takes the image and the camera model as the input, and outputs an undistorted image. The image is then converted to the HSV color space and a thresholding algorithm is applied to obtain only the pixels of a certain color. Contours are then extracted from the binarized image and further processed.

### Contour Extraction
The contours previously obtained are first checked for a minimum pixel count. Contours smaller than this minimum are discarded. The center of the contour is obtained and then the corners are found by computing the convex hull of the contour.
    Firstly, we compare the area enclosed by the hull and the total area of the segment (For a convex polygon these must be almost equal). Secondly, since dimensions of the boxes are much smaller than the height from which they are viewed, the boxes will appear as quadrilaterals (hexagons at most). So we compare the lengths of the diagonals of the segment, for a regular polygon these must almost be equal.

Contours that are valid after these checks are added to a vector of valid objects, which is the final output of the object detection algorithm.

![Initial image](https://i.imgur.com/cwcs3GJm.png "Intial image")        ![Thresholded image](https://i.imgur.com/fTXjNjEm.png "Thresholded Image")

## Location Estimation
 Once the object detection algorithm produces a vector containing all the data of valid objects, the height data from the LiDaR sensor and the camera model is used to calculate matrices that transform coordinates from the image frame into the camera frame, then into the MAV frame and finally into the global frame. These coordinates are then relayed  to the ground station for map generation and also relayed to the other MAVs.

![](https://i.imgur.com/2JE1fACm.png "With estimated pose of camera")