## Load And Retarget ##

Select the armature and press Load And Retarget.

![load and retarget.png](images/3730352525-load_and_retarget.png)

A file selector appears. Select the BVH file that you want to retarget and press Load And Retarget.

![030 load.png](images/1089379474-030_load.png)

After a while the animation is loaded and the character moves. Note the keyframes in the timeline.

![040 walk.png](images/2704301220-040_walk.png)

**Tip**: Loading an animation to a high-poly character can take quite a long time, because the viewport is updated after each frame that is loaded. You can speed up the loading considerably (typically by a factor of ten or more) if you put all meshes in a separate collection which is excluded from the scene when the animation is loaded. In this case, the meshes don't belong to the scene at load time and don't have to be updated. The DAZ importer automatically creates a separate collection for the meshes to make it easy to exclude them from the scene, cf. https://diffeomorphic.blogspot.com/2020/01/posing-performance.html.


### The import options ###

#### Start Frame ####

First frame in the BVH file to be used. Frames before this are ignored.

#### Last Frame ####

Last frame in the BVH file to be used. Frames after this are ignored. If the length of the BVH animation is shorter that this, the animation is not truncated.

#### Source Rig Orientation #### 

(X,Y,Z) are the Euler angles for rotating the rest pose of the armature in the BVH file to the Blender default (+Z up and -Y forward). The armatures must be oriented in the Blender way for retargeting to work. The default values work if the source rig orientation is +Y up and +Z forward.

![unoriented.png](images/2202224638-unoriented.png)

Armatures in rest pose from two different bvh files, imported with Source Rig Orientation = (0, 0, 0). The left armature has +Y up and +Z forward, the right has +Y up and +X forward.

![oriented.png](images/1751746590-oriented.png)

The same armatures imported with Source Rig Orientation = (90, 0, 0) and (90, 0, 90), respectively. Both armatures are oriented with the Blender convention, +Z up and -Y forward.

The pictures above show two armatures imported from different BVH files with the appropriate values of Source Rig Orientation.

#### Subsample ####

Only import every n:th frame, where n is the Subsample Factor. This can be used for quickly previewing an animation. If Use Default Subsample is enabled, the subsample factor is chosen to match the frame rate in Blender with the BVH file .

![080 subsample.png](images/3654426000-080_subsample.png)

#### Source Rig ####

Select the type of rig in the BVH file, in order to find the correspondence between bones in the source and target armatures. If Auto Source is enabled, the add-on will attempt to identify the armature based on bone names.

![source armature.png](images/3899236374-source_armature.png)

If Auto Source is disabled, two drop-down lists appear which allow you to choose the source armature type and the source T-pose. If the Source Armature is set to Automatic, the add-on attempts to identify the bones based on the bone hierarchy and bone locations in the reference T-pose.

![source armatures.png](images/1418788455-source_armatures.png)

If the armature in the bvh file has a reasonable rest pose, the T-pose should be set to Default. This is the case for most bvh files. However, in some cases, e.g. the male bvh files from ACCAD and bvh files exported from Endorphin, the rest pose is very strange. In that case we must specify the rest pose manually.

![source tposes.png](images/2561762638-source_tposes.png)

#### Target Rig ####

Select the type of the active, in order to find the correspondence between bones in the source and target armatures. If Auto Target is enabled, the add-on will attempt to identify the bones based on the bone hierarchy and bone names.

![target armature.png](images/3352774499-target_armature.png)

If Auto Target is disabled, two drop-down lists appear which allow you to choose the source armature type and the source T-pose. If the Target Armature is set to Automatic, the add-on attempts to identify the bones based on the bone hierarchy and bone locations in the reference T-pose.

![target armatures.png](images/1408049809-target_armatures.png)

If the target armature has a reasonable rest pose, the target T-pose should be set to Default. However, if we for some reason want to retarget the animation to an armature with a strange rest pose, we could specify that T-pose here. In that case the target rig could be set to Automatic, because bone identification takes place when the armature is in the reference T-pose.

![target tposes.png](images/123914484-target_tposes.png)


#### Scale ####
Animation of translations depend on the scale of the character and the units used. The Scale value scales location f-curves. If Auto Scale is enabled, the Scale value is determined by matching the lengths of the left thigh bones. The reason for this choice is that the thigh can be readily identified (unlike e.g. the spine bones), and that it gives a reasonable scale for walk-cycles.

![110 scale.png](images/3027541028-110_scale.png)

If an animation has been imported with the wrong scale factor, it can easily be fixed afterwards in the graph editor; just scale the location f-curves in the y direction.

#### Bend Positive ####

Mocap data can be flawed and retargeting is imperfect, especially when the proportions of the target character differs significantly fom the character in the bvh file. In particular, elbows and knees may bend backwards, which looks very strange. If Bend Positive is enabled, the bending angles for elbows and knees are constrained to be positive.

#### Time Scale ####

Scale the animation in time with the Time-Scale Factor, i.e. scale all f-curves in the x direction. Can be used together with the Subsample factor to create an animation with fewer keyframes but with the same timing.

![120 time-scale.png](images/330830763-120_time-scale.png)

Time-scaling the animation when it is loaded has a major advantage compared to simply scaling the f-curves in the graph editor: additional keyframes are added when needed. In the picture below the hip bone's y quaternion value jumps from +1 to -1 between frames 10 and 11. However, this does not reflect a jump in the real rotation, but is merely the way quaternions work; the same rotation can be represented by two different quaternions.

![timescale.png](images/2987860224-timescale.png)

If we time scale all f-curves by a factor two, frames 20 and 22 have the two different quaternion representations for the same rotation. However, in the intermediate frame 21 the y component is 0 (halfway between +1 and -1), which corresponds to a completely different rotation. If we instead import the animation with Time Scale = 2, an extra keyframe is added at frame 21 to make the animation smooth.

![flips.png](images/1510948809-flips.png)

#### Simplify F-Curves ####

If this option is enabled, unnecessary keys are removed from the f-curves. A key is deemed unnecessary if removing it changes the frame by Max Loc Error (for location f-curves) or Max Rot Error (for rotation f-curves).

![130 simplify.png](images/3376882086-130_simplify.png)

* Only Visible F-Curves: Simplification only affects visible f-curves.
* Only Selected Bones: Simplfication only affects f-curves for selected bones.
* Only Between Markers: Simplifcation only affects frames between two selected markers on the time-line.
* Max Loc Error: Maximal error for location f-curves.
* Max Rot Error: Maximal error for rotation f-curves, in degrees (for Euler angles). If the rotation is described by quaternions, the error is divided by 180.