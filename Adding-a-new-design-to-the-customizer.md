I will do a few examples with you on Blender.

## Head example

 First you can open up the reference file that can be found in `extra/reference_files/`: 

![1](img/head/head_1.png)

Then import your model inside Blender and scale it approximately to the reference design.

![2](img/head/head_2.png)
![3](img/head/head_3.png)

Then delete the reference design and place your design on top of the bones.

![4](img/head/head_4.png)

You can now rig your design with the reference bones by clicking on the mesh and THEN the bones and press CTRL + P and select **Set parent to -> with automatic weights**:

![6](img/head/head_6.png)

You can check that the rigging step worked well by going into the pose mode and moving the bones:

![7](img/head/head_7.png)

You can also repair weight errors in the weight pain mode like so: (red means that the mesh will follow the bone, blue means the mesh won't move)

![8](img/head/head_8.png)


Once all these steps have been done you can export the model using the GLTF exporter: [https://github.com/KhronosGroup/glTF-Blender-Exporter](https://github.com/KhronosGroup/glTF-Blender-Exporter)

## Arm example