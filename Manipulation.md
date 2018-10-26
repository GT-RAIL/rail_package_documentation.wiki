RAIL supports a modular 3D perception and manipulation pipeline.  Below, we include a sample full manipulation pipeline, a list of relevant packages, and instructions on adding your own modules to the pipeline.

## Sample Pipeline

![sample manipulation pipeline](https://www.lucidchart.com/publicSegments/view/3c50ec6c-e0a6-4416-9f71-cae782502fee/image.png)

1. Taking data from a depth sensor as input, [rail_segmentation](https://github.com/GT-RAIL/rail_segmentation) can perform surface detection and point cloud clustering, resulting in a set of unlabeled clusters.  These clusters include a calculated set of features, as well as an associated 2D cropped image.
1. We can perform either closed-world (for a set of known objects) or open-world (for an environment with unknown or very large sets of objects) recognition.  Closed-world recognition can be performed by running a classifier on the features calculated for each point cloud cluster.  For example classifiers and additional features, see [hlpr_perception](https://github.com/HLP-R/hlpr_perception).  Open-world recognition can be performed with the deep neural network wrapped by [rail_object_detection](https://github.com/GT-RAIL/rail_object_detection).
1. We maintain two packages which can calculate and rank grasps for a selected object-of-interest.  [fetch_grasp_suggestion](https://github.com/fetchrobotics/fetch_grasp_suggestion) is designed specifically for object pick-and-place.  For manipultaion of larger objects, such as drawers, cabinets, or other containers, we recommend [rail_grasp_calculation](https://github.com/GT-RAIL/rail_grasp_calculation).
1. The ranked grasps are passed to [MoveIt!](http://wiki.ros.org/moveit) as motion planning goals.
1. A platform-specific robot control package executes the trajectory planned by [MoveIt!](http://wiki.ros.org/moveit).

## List of Packages
See the individual documentation for each package at the following links.

**Manipulation packages:**
* [rail_manipulation_msgs](https://github.com/GT-RAIL/rail_manipulation_msgs) (generalized)
* [rail_segmentation](https://github.com/GT-RAIL/rail_segmentation) (generalized)
* [hlpr_perception](https://github.com/HLP-R/hlpr_perception) (generalized)
* [rail_object_detection](https://github.com/GT-RAIL/rail_object_detection) (generalized)
* [fetch_grasp_suggestion](https://github.com/fetchrobotics/fetch_grasp_suggestion) (generalized for 2-finger grippers)
* [rail_grasp_calculation](https://github.com/GT-RAIL/rail_grasp_calculation) (generalized for 2-finger grippers)
* [rail_agile_grasp](https://github.com/GT-RAIL/rail_agile) (generalized for 2-finger grippers)
* moveit packages (robot-specific) - see [[robot specific packages]] for details
* robot control packages (robot-specific) - see [[robot specific packages]] for details

**Supporting packages:**
* robot description packages (robot-specific) - see [[robot specific packages]] for details
* [camera_robot_calibration](https://github.com/GT-RAIL/camera_robot_calibration) (generalized)

## Extending/modifying the pipeline
Our manipulation pipeline is designed to be modular, and thus new packages can easily be added, or existing packages can be replaced.  We maintain a standalone ROS message package, [rail_manipulation_msgs](https://github.com/GT-RAIL/rail_manipulation_msgs), which contains all of the message, service, and action types expected by existing modules in our pipeline.  Please design new packages using the existing messages wherever possible.  If you need new message types, feel free to make a pull request to the [rail_manipulation_msgs](https://github.com/GT-RAIL/rail_manipulation_msgs) repository.

If you develop a new or alternative module, email the maintainers and we'll update the documentation!