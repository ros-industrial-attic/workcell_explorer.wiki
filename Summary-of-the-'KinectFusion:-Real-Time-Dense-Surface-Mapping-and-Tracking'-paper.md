Notes made while reading the [Kinect Fusion research paper](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/ismar2011.pdf). 

## Abstract 

* **Task**: Real-time mapping of indoor scene -> provide a single global [implicit surface](http://paulbourke.net/geometry/implicitsurf/) model of the scene in real time.
* Current sensor pose obtained by tracking current depth frame relative to global surface model using the [ICP algorithm](https://en.wikipedia.org/wiki/Iterative_closest_point). 
* Showcase advantage of tracking against the full model instead of tracking in a frame-to-frame manner. 

## Introduction

* Research in Structure for motion (SFM) and Multi-view stereo methods provide camera tracking and sparse reconstruction, even dense reconstruction in some cases, however not in real-time. 
* SLAM systems such as MonoSLAM and PTAM focus on real-time markerless tracking. Provide camera tracking and sparse 3-D reconstruction and not dense reconstruction. 
* Using Multi-view Stereo (MVS) methods with PTAM have evolved. However, with the growth of camera technology, Time of Flight (ToF) or structured light sensors like the Kinect are broadly used for reconstruction. 

**Kinect Fusion**: 
1. Tracks 6-DOF camera pose using all live data available (not a feature-based subset).
2. Integrate depth measurements directly into the global dense volumetric model (Model changes dynamically with a change in the view). 
3. GPU for high speed tracking and volumetric reconstruction. 

## Background 

1. **The Kinect Sensor**
    1. Holes where structured light depth reading not found.
    2. Motion blur -> Loss of data 

2. **Drift-Free SLAM for AR: Review of related SLAM literature**
    1. SFM -> Had tracked camera motion incrementally/ accumulated drift / Needed offline optimisation. 
    2. Monocular cameras -> High computational cost. 
    3. More advantageous to do tracking assuming current scene model is accurate and mapping using global optimisation (as in PTAM). 

3. **Dense Tracking and Mapping by Scan alignment** 
    1. Use of active depth sensors to align multiple scene by minimising distance measures between scans instead of feature extraction and matching.
    2. Used majorly in 6DOF Scan alignment and surface reconstruction. 
    3. **ICP**- Data alignment as a nonlinear optimisation problem. Correspondence between scans are approximated using the closest pairs of points found in the previous iteration. Allows faster convergence. 

4. **Dense Scene Representations (How to represent the 3-D data)** 
    1. Occupancy mapping- Space represented using grid of cells which have an associated probability of occupancy(whether that block is filled or not).
    2. Signed Distance function (SDF)- Surface = zeros, +ve values (increase with distance from surface), -ve values (decrease with distance from surface). Truncated Signed distance function (TSDF) is used to prevent surfaces interfering with each other (in cases of occlusions). Use L1 norm of TSDF data for high-precision maps. 
    3. Easier to access data from TSDF for surfaces as compared to occupancy mapping approaches. 
    4. Use raycasting to extact connected services only in the desired view frustum. 

5. **Dense SLAM with Active Depth Sensing**
    1. Main focus of Kinect Fusion is the ability to fuse larger scenes with faster camera motion. 

## Method 

Steps involved in the method:
+ **Surface Measurement**- Generate dense vertex map and normal map pyramid from raw depth. 
+ **Surface reconstruction update**- Global scene fusion process, given pose of a new sensor frame, find surface measurement and integrate it into scene using TSDF representation. 
+ **Surface Prediction**- Close loop between mapping and localization by tracking depth frame against globally fused model -> Raycasting the SDF into estimated frame to provide surface prediction against which the live depth map is aligned. 
+ **Sensor Pose estimation**- Sensor tracking using ICP between predicted surface and current sensor measurement. 

Refer to page 4 of the [Kinect Fusion research paper](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/ismar2011.pdf) for block diagram of the process. 


## Experiments 


## Geometry Aware AR 

## Conclusion 