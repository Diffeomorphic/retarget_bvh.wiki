## Global Edit ##

![global edit.png](images/2966013187-global_edit.png)

* [Shift Animation](Edit_Global_Shift_Animation): Shift the keys for the selected bones at all keyframes.If two markers are selected, only the keyframes between the markers are deleted.
* [Keep Feet Above Floor](Edit_Global_Keep_Feet_Above_Floor): If a mesh object (typically a plane) is selected, shift the keyframes to keep the affected feet above the plane. The plane does not necessarily lie in the XY plane; if the plane is tilted, the feet are kept on the plane’s upper side. If no plane is selected, the feet are kept above the XY plane (z = 0). The IK feet are affected if the rig has and uses IK legs, otherwise the FK feet are kept above the floor. If two markers are selected, only the keyframes inbetween are shifted.
* [Fixate Bone Locations](Edit_Global_Fixate_Bone_Locations): Replace all location keys by their average. Only selected bones and keyframes between selected markers are affected.
* [Simplify F-Curves](Edit_Global_Simplify_F-Curves): Simplify F-curves by removing unnecessary keyframes.
* [Time-Scale F-Curves](Edit_Global_Time-Scale_F-Curves): Scale F-curves in time.