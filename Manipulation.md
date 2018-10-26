TODO (Dave):

![sample manipulation pipeline](https://www.lucidchart.com/publicSegments/view/ed0b31fb-5bc9-46a4-ae6d-f8258936f9c4/image.png)

List of Packages:
* rail_manipulation_msgs (generalized)
* rail_segmentation (generalized)
* hlpr_perception (generalized)
* rail_object_detector (generalized)
* fetch_grasp_suggestion (generalized for 2-finger)
* rail_grasp_calculation (generalized for 2-finger)
* rail_agile_grasp (generalized for 2-finger)
* moveit packages (robot-specific)
* robot control packages (robot-specific)

Pre-requisites:
* robot description packages (robot-specific)
* extrinsic calibration, camera_robot_calibration (generalized)

Flowchart:
* general object manipulation (open- or closed-world, for pick-and-place objects or cabinet/drawer manipulation)

Extending/modifying the pipeline:
* using rail_manipulation_msgs