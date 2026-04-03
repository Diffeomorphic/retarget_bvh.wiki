## OPERATORS IN bpy.ops.mcp ##

**bpy.ops.mcp.animlayer_add**() 

  Add an animation layer

---
**bpy.ops.mcp.animlayer_move**(*up = False*) 

  Move an animation layer

** Parameters: **

  Use import_daz.setSelection(list_of_False) to specify input False.

* *up* (boolean) - up

---
**bpy.ops.mcp.animlayer_remove**() 

  Remove an animation layer

---
**bpy.ops.mcp.bake_animlayers**(*useAllFrames = True, startFrame = 1, endFrame = 250*) 

  Bake all animation layers to a single action

** Parameters: **

  Use import_daz.setSelection(list_of_False) to specify input False.

* *useAllFrames* (boolean) - Import all frames in file
* *startFrame* (int) - Starting frame for the animation
* *endFrame* (int) - Last frame for the animation

---
**bpy.ops.mcp.center_animation**() 

  Center hip at frame 0

---
**bpy.ops.mcp.clear_bones**() 

  For selected bones, clear pose at current frame
and shift pose at other frames

---
**bpy.ops.mcp.delete_action**() 

  Delete the action selected in the action list

---
**bpy.ops.mcp.delete_all_actions**() 

  Delete all action

---
**bpy.ops.mcp.error**() 

  (undocumented operator)

---
**bpy.ops.mcp.fix_genesis38**() 

  Move animation from bend to twist bones for Genesis 3 and 8

---
**bpy.ops.mcp.fixate_bone**(*useAllFrames = True, startFrame = 1, endFrame = 250, fixX = True, fixY = True, fixZ = True*) 

  Keep bone location fixed (local coordinates)

** Parameters: **

  Use import_daz.setSelection(list_of_False) to specify input False.

* *useAllFrames* (boolean) - Import all frames in file
* *startFrame* (int) - Starting frame for the animation
* *endFrame* (int) - Last frame for the animation
* *fixX* (boolean) - Fix Local X Location
* *fixY* (boolean) - Fix Local Y Location
* *fixZ* (boolean) - Fix Local Z Location

---
**bpy.ops.mcp.identify_source_rig**() 

  Identify the source rig type of the active armature

---
**bpy.ops.mcp.identify_target_rig**() 

  Identify the target rig type of the active armature.

---
**bpy.ops.mcp.init_known_rigs**() 

  (Re)load all json files in the known_rigs directory.

---
**bpy.ops.mcp.list_source_rig**() 

  List the bone associations of the active source rig

---
**bpy.ops.mcp.list_target_rig**() 

  List the bone associations of the active target rig

---
**bpy.ops.mcp.load_and_rename_bvh**(*useTimeScale = False, factor = 1.000, useAutoTarget = True, useAutoSource = True, useAutoScale = True, useNormalizeSource = True, useAllFrames = True, startFrame = 1, endFrame = 250, orientation = '', scale = 1.000, ssFactor = 1, useDefaultSS = True, axis_forward = '-Z', axis_up = 'Y'*) 

  Load armature from bvh file and rename bones

** Parameters: **

  Use import_daz.setSelection(list_of_False) to specify input False.

* *useTimeScale* (boolean) - Scale F-curves in time after loading
* *factor* (float) - Factor for rescaling time
* *useAutoTarget* (boolean) - Find target rig automatically
* *useAutoSource* (boolean) - Find source rig automatically
* *useAutoScale* (boolean) - Rescale skeleton to match target
* *useNormalizeSource* (boolean) - Remove translations
* *useAllFrames* (boolean) - Import all frames in file
* *startFrame* (int) - Starting frame for the animation
* *endFrame* (int) - Last frame for the animation
* *orientation* (enum in []) - Global orientation presets.
Some applications can produce different orientations,
in that case use Manual
* *scale* (float) - Scale the BVH by this value
* *ssFactor* (int) - Sample only every n:th frame
* *useDefaultSS* (boolean) - Subsample based on difference in frame rates between BVH file and Blender
* *axis_forward* (enum in ['X', 'Y', 'Z', '-X', '-Y', '-Z']) - Forward
* *axis_up* (enum in ['X', 'Y', 'Z', '-X', '-Y', '-Z']) - Up

---
**bpy.ops.mcp.load_and_retarget**(*files = [], directory = "", useElbows = True, useKnees = True, useBendPositive = True, useVisible = False, useBones = True, useKeys = True, useSelected = False, useMarkers = False, useSimplify = False, maxErrLoc = 0.010, maxErrRot = 0.100, maxErrScale = 0.010, maxErrKey = 0.010, useTimeScale = False, factor = 1.000, useCenterAnimation = True, useAutoTarget = True, useAutoSource = True, useAutoScale = True, useNormalizeSource = True, useAllFrames = True, startFrame = 1, endFrame = 250, orientation = '', scale = 1.000, ssFactor = 1, useDefaultSS = True, useNLA = False, axis_forward = '-Z', axis_up = 'Y'*) 

  Load animation from bvh file to the active armature

** Parameters: **

* *directory* (string) - File directory
* *files* (list) - List of files in the form {"name" : filename}
* *useElbows* (boolean) - Keep elbow bending positive
* *useKnees* (boolean) - Keep knee bending positive
* *useBendPositive* (boolean) - Ensure that elbow and knee bending is positive
* *useVisible* (boolean) - Only visible F-curves
* *useBones* (boolean) - Include bone F-curves
* *useKeys* (boolean) - Include key F-curves
* *useSelected* (boolean) - Only F-curves for selected bones
* *useMarkers* (boolean) - Only between markers
* *useSimplify* (boolean) - Simplify F-curves
* *maxErrLoc* (float) - Max error for location FCurves when doing simplification
* *maxErrRot* (float) - Max error for rotation (degrees) FCurves when doing simplification
* *maxErrScale* (float) - Max error for scale FCurves when doing simplification
* *maxErrKey* (float) - Max error for key FCurves when doing simplification
* *useTimeScale* (boolean) - Scale F-curves in time after loading
* *factor* (float) - Factor for rescaling time
* *useCenterAnimation* (boolean) - Move frame 0 to origin
* *useAutoTarget* (boolean) - Find target rig automatically
* *useAutoSource* (boolean) - Find source rig automatically
* *useAutoScale* (boolean) - Rescale skeleton to match target
* *useNormalizeSource* (boolean) - Remove translations
* *useAllFrames* (boolean) - Import all frames in file
* *startFrame* (int) - Starting frame for the animation
* *endFrame* (int) - Last frame for the animation
* *orientation* (enum in []) - Global orientation presets.
Some applications can produce different orientations,
in that case use Manual
* *scale* (float) - Scale the BVH by this value
* *ssFactor* (int) - Sample only every n:th frame
* *useDefaultSS* (boolean) - Subsample based on difference in frame rates between BVH file and Blender
* *useNLA* (boolean) - Create a NLA strip for each loaded action
* *axis_forward* (enum in ['X', 'Y', 'Z', '-X', '-Y', '-Z']) - Forward
* *axis_up* (enum in ['X', 'Y', 'Z', '-X', '-Y', '-Z']) - Up

---
**bpy.ops.mcp.load_bvh**(*files = [], directory = "", useAllFrames = True, startFrame = 1, endFrame = 250, orientation = '', scale = 1.000, ssFactor = 1, useDefaultSS = True, useDeleteFbx = True, axis_forward = '-Z', axis_up = 'Y'*) 

  Load an armature from a bvh file

** Parameters: **

* *directory* (string) - File directory
* *files* (list) - List of files in the form {"name" : filename}
* *useAllFrames* (boolean) - Import all frames in file
* *startFrame* (int) - Starting frame for the animation
* *endFrame* (int) - Last frame for the animation
* *orientation* (enum in []) - Global orientation presets.
Some applications can produce different orientations,
in that case use Manual
* *scale* (float) - Scale the BVH by this value
* *ssFactor* (int) - Sample only every n:th frame
* *useDefaultSS* (boolean) - Subsample based on difference in frame rates between BVH file and Blender
* *useDeleteFbx* (boolean) - Delete imported FBX objects
* *axis_forward* (enum in ['X', 'Y', 'Z', '-X', '-Y', '-Z']) - Forward
* *axis_up* (enum in ['X', 'Y', 'Z', '-X', '-Y', '-Z']) - Up

---
**bpy.ops.mcp.load_t_pose**(*check_existing = True*) 

  Load T-pose from file

** Parameters: **

  Use import_daz.setSelection(list_of_False) to specify input False.

* *check_existing* (boolean) - Check and warn on overwriting existing files

---
**bpy.ops.mcp.loop_fcurves**(*useVisible = False, useBones = True, useKeys = True, useSelected = False, useMarkers = False, blendRange = 5, loopInPlace = False, deleteOutside = False*) 

  Make the beginning and end of the selected time range connect smoothly. Use before repeating.

** Parameters: **

  Use import_daz.setSelection(list_of_False) to specify input False.

* *useVisible* (boolean) - Only visible F-curves
* *useBones* (boolean) - Include bone F-curves
* *useKeys* (boolean) - Include key F-curves
* *useSelected* (boolean) - Only F-curves for selected bones
* *useMarkers* (boolean) - Only between markers
* *blendRange* (int) - Blend Range
* *loopInPlace* (boolean) - Remove Location F-curves
* *deleteOutside* (boolean) - Delete all keyframes outside the looped region

---
**bpy.ops.mcp.message**() 

  (undocumented operator)

---
**bpy.ops.mcp.mute_ik_constraints**() 

  Mute all IK and limit rotation constraints

---
**bpy.ops.mcp.normalize_source_rig**() 

  Remove locations for bones with parent,
and remove object transformations

---
**bpy.ops.mcp.normalize_target_rig**() 

  Change rotation mode to quaternion,
and mute limit constraints

---
**bpy.ops.mcp.put_in_src_t_pose**(*autoRig = True*) 

  Put the character into T-pose

** Parameters: **

  Use import_daz.setSelection(list_of_False) to specify input False.

* *autoRig* (boolean) - Find rig automatically

---
**bpy.ops.mcp.put_in_trg_t_pose**(*autoRig = True*) 

  Put the character into T-pose

** Parameters: **

  Use import_daz.setSelection(list_of_False) to specify input False.

* *autoRig* (boolean) - Find rig automatically

---
**bpy.ops.mcp.remove_frame_zero**() 

  Remove all keys from frame 0

---
**bpy.ops.mcp.rename_active_to_selected**(*useAutoTarget = True, useAutoSource = True, useAutoScale = True, useNormalizeSource = True, useTimeScale = False, factor = 1.000*) 

  Rename bones of selected (source) armatures and scale it to fit the active (target) armature

** Parameters: **

  Use import_daz.setSelection(list_of_False) to specify input False.

* *useAutoTarget* (boolean) - Find target rig automatically
* *useAutoSource* (boolean) - Find source rig automatically
* *useAutoScale* (boolean) - Rescale skeleton to match target
* *useNormalizeSource* (boolean) - Remove translations
* *useTimeScale* (boolean) - Scale F-curves in time after loading
* *factor* (float) - Factor for rescaling time

---
**bpy.ops.mcp.repeat_fcurves**(*useVisible = False, useBones = True, useKeys = True, useSelected = False, useMarkers = False, repeatNumber = 1*) 

  Repeat the part of the animation between selected markers n times

** Parameters: **

  Use import_daz.setSelection(list_of_False) to specify input False.

* *useVisible* (boolean) - Only visible F-curves
* *useBones* (boolean) - Include bone F-curves
* *useKeys* (boolean) - Include key F-curves
* *useSelected* (boolean) - Only F-curves for selected bones
* *useMarkers* (boolean) - Only between markers
* *repeatNumber* (int) - Repeat Number

---
**bpy.ops.mcp.rest_current_pose**() 

  Change rest pose to current pose

---
**bpy.ops.mcp.retarget_renamed_to_active**(*useCenterAnimation = True, useAutoTarget = True, useAllFrames = True, startFrame = 1, endFrame = 250*) 

  Retarget animation from the renamed source armature (selected) to the target (active) armature.

** Parameters: **

  Use import_daz.setSelection(list_of_False) to specify input False.

* *useCenterAnimation* (boolean) - Move frame 0 to origin
* *useAutoTarget* (boolean) - Find target rig automatically
* *useAllFrames* (boolean) - Import all frames in file
* *startFrame* (int) - Starting frame for the animation
* *endFrame* (int) - Last frame for the animation

---
**bpy.ops.mcp.retarget_selected_to_active**(*useCenterAnimation = True, useAutoTarget = True, useAutoSource = True, useAutoScale = True, useNormalizeSource = True, useAllFrames = True, startFrame = 1, endFrame = 250*) 

  Retarget animation to the active (target) armature from the other selected (source) armatures

** Parameters: **

  Use import_daz.setSelection(list_of_False) to specify input False.

* *useCenterAnimation* (boolean) - Move frame 0 to origin
* *useAutoTarget* (boolean) - Find target rig automatically
* *useAutoSource* (boolean) - Find source rig automatically
* *useAutoScale* (boolean) - Rescale skeleton to match target
* *useNormalizeSource* (boolean) - Remove translations
* *useAllFrames* (boolean) - Import all frames in file
* *startFrame* (int) - Starting frame for the animation
* *endFrame* (int) - Last frame for the animation

---
**bpy.ops.mcp.save_t_pose**(*check_existing = True, onlyMcpBones = False*) 

  Save current pose as .json file

** Parameters: **

  Use import_daz.setSelection(list_of_False) to specify input False.

* *check_existing* (boolean) - Check and warn on overwriting existing files
* *onlyMcpBones* (boolean) - Only Mcp Bones

---
**bpy.ops.mcp.set_all_fake_user**(*fake = False*) 

  Add or remove fake users from all actions

** Parameters: **

  Use import_daz.setSelection(list_of_False) to specify input False.

* *fake* (boolean) - Add or remove fake user

---
**bpy.ops.mcp.set_current_action**() 

  Set the action selected in the action list as the current action

---
**bpy.ops.mcp.set_fake_user**() 

  Make selected actions fake and others unfake

---
**bpy.ops.mcp.shift_animation**() 

  Shift the animation globally for selected boens

---
**bpy.ops.mcp.simplify_fcurves**(*useVisible = False, useBones = True, useKeys = True, useSelected = False, useMarkers = False, useSimplify = False, maxErrLoc = 0.010, maxErrRot = 0.100, maxErrScale = 0.010, maxErrKey = 0.010*) 

  Simplify F-curves

** Parameters: **

  Use import_daz.setSelection(list_of_False) to specify input False.

* *useVisible* (boolean) - Only visible F-curves
* *useBones* (boolean) - Include bone F-curves
* *useKeys* (boolean) - Include key F-curves
* *useSelected* (boolean) - Only F-curves for selected bones
* *useMarkers* (boolean) - Only between markers
* *useSimplify* (boolean) - Simplify F-curves
* *maxErrLoc* (float) - Max error for location FCurves when doing simplification
* *maxErrRot* (float) - Max error for rotation (degrees) FCurves when doing simplification
* *maxErrScale* (float) - Max error for scale FCurves when doing simplification
* *maxErrKey* (float) - Max error for key FCurves when doing simplification

---
**bpy.ops.mcp.stitch_actions**(*blendRange = 5, firstAction = '', secondAction = '', firstEndFrame = 1, secondStartFrame = 1, actionTarget = 'Stitch new', outputActionName = "Stitched"*) 

  Stitch two action together seamlessly

** Parameters: **

  Use import_daz.setSelection(list_of_False) to specify input False.

* *blendRange* (int) - Blend Range
* *firstAction* (enum in []) - First Action
* *secondAction* (enum in []) - Second Action
* *firstEndFrame* (int) - First End Frame
* *secondStartFrame* (int) - Second Start Frame
* *actionTarget* (enum in ['Stitch new', 'Prepend second']) - Action Target
* *outputActionName* (string) - Output Action Name

---
**bpy.ops.mcp.timescale_fcurves**(*useTimeScale = False, factor = 1.000*) 

  Scale F-curves in time

** Parameters: **

  Use import_daz.setSelection(list_of_False) to specify input False.

* *useTimeScale* (boolean) - Scale F-curves in time after loading
* *factor* (float) - Factor for rescaling time

---
**bpy.ops.mcp.transfer_to_peers**(*useAllFrames = True, startFrame = 1, endFrame = 250*) 

  Transfer bone location to other bones with same parent

** Parameters: **

  Use import_daz.setSelection(list_of_False) to specify input False.

* *useAllFrames* (boolean) - Import all frames in file
* *startFrame* (int) - Starting frame for the animation
* *endFrame* (int) - Last frame for the animation

---
**bpy.ops.mcp.unmute_ik_constraints**() 

  Unmute all IK and limit rotation constraints

---
**bpy.ops.mcp.verify_source_rig**() 

  Verify the source rig type of the active armature

---
**bpy.ops.mcp.verify_target_rig**() 

  Verify the target rig type of the active armature

---