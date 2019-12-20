# Tunable Constants

There are a number of constants that may need to be tweaked in order to allow NaturalMouseTracker to work with your setup. They are set within the code, labelled as follows.

## Detect Mice
* `entranceX, entranceY`: The upper-left coordinates of the entry/exit zone. If this is not in the bottom-right quadrant of the image as it is in the standard setup, some adjustments will need to be made.
* `maxSwapDistance`: The maximum distance wherein mice can be labelled erroneously by the RFID readers. Measured in pixels.
* `minSwapIOU`: The minimum IOU that beyond which, if a mouse disappears sharing this IOU or greater with another mouse, that other mouse must be replaced with a dummy tag.
* `readerMap`: The mapping of the reader values to locations on the image.

### Mouse Tracker
* `totalAllowedVis`: The total number of frames the visual tracker can track a mouse for.
* `kVelocityDiff`: The weighting of the velocity difference in comparison to the IOU.

## Head Tail Label
* `likelihood_thresh`: The threshold of certainty for points returned from DeepLabCut to be used.

## Classify Behaviours
* `group_radius`: The radius within which mice are considered to be 'in a group'.
* `social_radius`: The radius within which mice are considered to be possibly interacting. 
* `velocity_thresh`: Threshold above which mice are considered to be moving.


