People Detection at RAIL consists of ad-hoc pipelines created from combinations of various third-party and RAIL-maintained packages. The following flowchart showcases some of the most common pipelines that have been used within the lab:

![Sample Pipelines](https://www.lucidchart.com/publicSegments/view/41cb180a-ce8d-4849-81ce-bfa0a5323985/image.png)

Note:

1. All current RAIL-maintained detectors provide 2D detections that are then projected to 3D (if needed) using the point cloud. The code to project to 3D lives in the `rail_people_detection` package.
1. If multiple packages provide different sources of person detection, for example face detections from one package and leg detections from another package, then the code to fuse these into a single source of people detections also lives in the `rail_people_detection` package.

## List of packages:

RAIL-maintained packages:

* [rail_people_detection](https://github.com/GT-RAIL/rail_people_detection) (generalized to robots with RGB-D sensors)<br>&emsp;Metapackage with scripts to combine outputs from various person detectors.
* [rail_pose_estimation](https://github.com/GT-RAIL/rail_pose_estimation) (generalized)<br>&emsp;Performs human pose estimation by detecting skeletal keypoints in an RGB image
* [rail_face_detection](https://github.com/GT-RAIL/rail_face_detection) (generalized)<br>&emsp;Performs face detection and facial keypoint estimation in an RGB image
* [rail_object_detection](https://github.com/GT-RAIL/rail_object_detection) (generalized)<br>&emsp;Performs object recognition in an RGB image; people are returned as objects with the label `person`.

Third-party packages:

* [people/face_detector](https://github.com/banerjs/people/tree/indigo-devel/face_detector) (generalized to robots with RGB-D sensors)<br>&emsp;Willow Garage's face detector.<br>&emsp;We have a fork listed as a submodule in [rail_people_detection](https://github.com/GT-RAIL/rail_people_detection) to tweak parameter values, trained models, etc.
* [leg_tracker](https://github.com/petschekr/leg_tracker/tree/fetch) (generalized to mobile robots with a base laser scanner)<br>&emsp;Leg Detector and Tracker presented at [ICRA 2015](https://www.youtube.com/watch?v=F2Qx3O5AyBs).<br>&emsp;We have a fork listed as a submodule in [rail_people_detection](https://github.com/GT-RAIL/rail_people_detection) with parameters specific to our robots.

## Extending/modifying the pipeline

Our people detection pipeline does not presume to dictate the detectors that you should use or how you combine them. As a result, you may need to write some additional code to integrate your own detectors and/or create your pipeline, perhaps using our existing detectors and helper nodes.

If you develop a new type of person detector, email the maintainers so that we can update our documentation to also list your detector as an option!

If you develop new code to combine the outputs of existing detectors in new (and better) ways, feel free to make a pull request into the [`rail_people_detection`](https://github.com/GT-RAIL/rail_people_detection) repository so that we can make the method available to everyone else.