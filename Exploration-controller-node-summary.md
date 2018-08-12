This is a rough workflow of how the exploration controller node works. 

___

1) **Create an Explorer object** 

*Explorer object constructor details*

+ It will get the required Next Best views from the `/get_nbv` service 

2) **Move to Next Best View** 

+ Use the get_nbv service. 
+ Set target as the most highly ranked pose. 
+ Get position of the TSDF volume to set constraints on camera orientation. 
+ Set camera constraints. 
+ Load robot model, set planning scene and planning_pipeline pointers to be used with this application. 
+ Try all the given poses one by one. 
+ The `move_group` object is used to set different poses and give commands to the robotic manipulator to move from one pose to another. 
___

**Note**- In order that the camera does not lose track of the object it is tracking (ICP does not fail to align point clouds), the following constraints have been kept. These constraints can be removed/relaxed in case of simulations. 

**First constraint**

+ Keep TF frame 60 cm from the camera so that the camera can be facing the volume which is being imaged.

**Second constraint**

+ Allow free motion in the Z axis direction as we generally care only about where the camera is in X and Y position. 
___

