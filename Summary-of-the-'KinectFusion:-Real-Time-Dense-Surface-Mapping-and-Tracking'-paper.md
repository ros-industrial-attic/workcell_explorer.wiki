Notes made while reading the [Kinect Fusion research paper](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/ismar2011.pdf). 

## Abstract 

* **Task**: Real-time mapping of an indoor scene -> provide a single global [implicit surface](http://paulbourke.net/geometry/implicitsurf/) model of the scene in real time.
* Current sensor pose obtained by tracking current depth frame relative to global surface model using the [ICP algorithm](https://en.wikipedia.org/wiki/Iterative_closest_point). 
* Showcase advantage of tracking against the full model instead of tracking in a frame-to-frame manner. 

## Introduction

* Research in Structure for motion (SFM) and Multi-view stereo methods provide camera tracking and sparse reconstruction, even dense reconstruction in some cases, however not in real-time. 
* SLAM systems such as MonoSLAM and PTAM focus on real-time markerless tracking. Provide camera tracking and sparse 3-D reconstruction and not dense reconstruction. 
* Using Multi-view Stereo (MVS) methods with PTAM have evolved. However, with the growth of camera technology, Time of Flight (ToF) or structured light sensors like the Kinect are broadly used for reconstruction. 

**Kinect Fusion**: 
1. Tracks 6-DOF camera pose using all live data available (not a feature-based subset).
2. Integrate depth measurements directly into the global dense volumetric model (Model changes dynamically with a change in the view). 
3. GPU for high-speed tracking and volumetric reconstruction. 

## Background 

1. **The Kinect Sensor**
    1. Holes where structured light depth reading not found.
    2. Motion blur -> Loss of data 

2. **Drift-Free SLAM for AR: Review of related SLAM literature**
    1. SFM -> Had tracked camera motion incrementally/ accumulated drift / Needed offline optimization. 
    2. Monocular cameras -> High computational cost. 
    3. More advantageous to do tracking assuming current scene model is accurate and mapping using global optimization (as in PTAM). 

3. **Dense Tracking and Mapping by Scan alignment** 
    1. Use of active depth sensors to align multiple scenes by minimizing distance measures between scans instead of feature extraction and matching.
    2. Used majorly in 6DOF Scan alignment and surface reconstruction. 
    3. **ICP**- Data alignment as a nonlinear optimization problem. Correspondence between scans is approximated using the closest pairs of points found in the previous iteration. Allows faster convergence. 

4. **Dense Scene Representations (How to represent the 3-D data)** 
    1. Occupancy mapping- Space represented using a grid of cells which have an associated probability of occupancy(whether that block is filled or not).
    2. Signed Distance function (SDF)- Surface = zeros, +ve values (increase with distance from surface), -ve values (decrease with distance from surface). Truncated Signed distance function (TSDF) is used to prevent surfaces interfering with each other (in cases of occlusions). Use L1 norm of TSDF data for high-precision maps. 
    3. Easier to access data from TSDF for surfaces as compared to occupancy mapping approaches. 
    4. Use raycasting to extract connected services only in the desired view frustum. 

5. **Dense SLAM with Active Depth Sensing**
    1. The main focus of Kinect Fusion is the ability to fuse larger scenes with faster camera motion. 

## Method 

Steps involved in the method:
+ **Surface Measurement**- Generate dense vertex map and normal map pyramid from raw depth. 
+ **Surface reconstruction update**- Global scene fusion process, given pose of a new sensor frame, find surface measurement and integrate it into the scene using TSDF representation. 
+ **Surface Prediction**- Close the loop between mapping and localization by tracking depth frame against globally fused model -> Raycasting the SDF into the estimated frame to provide surface prediction against which the live depth map is aligned. 
+ **Sensor Pose estimation**- Sensor tracking using ICP between the predicted surface and current sensor measurement. 

Refer to page 4 of the [Kinect Fusion research paper](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/ismar2011.pdf) for a block diagram of the process. 

1. **Preliminaries**

+ Use constant camera calibration matrix K to transform from sensor plane -> image pixels. Transform a point from local frame k to global frame g using SE<sub>3</sub> 6DOF rigid body transformation matrix.
+ q= f(p)  includes perspective projections after homogenisation. 

2. **Surface Measurements**

+ At time k, raw depth map R<sub>k</sub>(u) at each image pixel u= (u,v)<sup>T</sup>
+ Get p<sub>k</sub>= R<sub>k</sub>(u)K<sup>-1</sup> (Metric point measurement in sensor frame k)
+ Apply [bilteral filter](https://en.wikipedia.org/wiki/Bilateral_filter) to obtain discontinuity preserved depth map with noise reduction D<sub>k</sub>(u). (Equation 2). 
+ Back-project filtered depth values to sensors frame of reference k which yields vertex map V<sub>k</sub> where V<sub>k</sub> = D<sub>k</sub>(u)K<sup>-1</sup>. 
+ Find normal vectors using cross product with neighboring map vertices. (Equation 4).
+ Vertex validity masks which put value of 0 if vertex is missing. 
+ Vertex and normal may pyramid- Bottom= Original bilateral filtered depth pyramid. 
+ Map vertex frame (using full homogenous transformation T) and normal vectors (using rotational transformation) frame into global frame. 

3. **Mapping as a surface reconstruction**

+ Averaging the SDFs of multiple point clouds aligned to the global frame gives us global surface fusion. 
+ Discretisation stored in GPU memory. Assume bijective mapping between the voxel and continuous TSDF.
+ Store two values at each TSDF location (current truncated signal F<sub>k</sub>(p) and weight vector W<sub>k</sub>(p)).
+ Truncate uncertainty of depth value such that it lies between -+ mu. Non-visible points above that value are ignored. SDF depicts the region of uncertainty only where the measurement exists. 
+Fusion is by taking a weighted average of all TSDFs computed for each depth map. (= denoising the global from all the noisy TSDF measurements)

4. **Surface prediction from ray casting the TSDF**

+ Compute a dense surface reconstruction by rendering the surface encoded in zero level. 
+ Surface prediction stored as a normal map and as a vertex map in reference to frame k. 
+ **This much to be figured out in this part**

5. *Sensor pose estimation**

+ Instead of using feature selection, a fast projection data association approach is taken up as very less motion is assumed from one frame to another. 
+ Track the current sensor frame by aligning a live surface measurement(V<sub>k</sub>,N<sub>k</sub>) against prediction from previous frame (V<sub>k-1</sub>,N<sub>k-1</sub>).
+ Relocalisation is required if the tracking has been lost. Interactive methods provided to users to get the tracking and mapping back on track. 

## Experiments 

1. **Metrically consistent reconstruction**

Steps taken up can be summarised as follows:

+ Fuse N TSDF frames using sensor pose estimates from frame to frame ICP, Frames 1.. L, L<N passed through mapping and tracking pipeline for incomplete loop closure, Frames 1.. N passed through tracking and mapping for complete loop closure. Repeatedly pass Frames 1.. N for M= 4 loops. 

2. **Processing Times**

+ Reconstruction increases with time steps. 

3. **Observations and Failure Modes**

+ Uses only depth data, so it is robust under a wide variety of working conditions. 
+ Fails if there is a large planar scene which fills most of the planar view. 

## Geometry Aware AR 

+ Simulation of virtual balls being put up in the environment (Lots of possibilities in the area of AR)

## Conclusion 

+ Always up to date fusion representation by using TSDF.
+ Accurate and robust tracking of camera pose by aligning depth points with the complete model.
+ Parallel algorithms for tracking and mapping. 

## Challenges

+ Large building not possible because of memory requirements and because of drift which will lead to misaligned point clouds -> Could be covered up by using KinectFusion with a sub-mapping framework which could add sparsity by using an adaptive grid representation. Techniques based on Octrees could help in getting better information.

## Possibilities

+ Automatic semantic segmentation which could lead to the adaption of reconstruction quality for specific objects or tasks. 
