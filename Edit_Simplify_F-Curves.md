## Simplify F-Curves ##

![simplify.png](images/1903477273-simplify.png)

* Only Visible F-Curves: Simplification only affects visible f-curves.
* Only Selected Bones: Simplfication only affects f-curves for selected bones.
* Only Between Markers: Simplifcation only affects frames between two selected markers on the time-line.
* Max Loc Error: Maximal error for location f-curves.
* Max Rot Error: Maximal error for rotation f-curves, in degrees (for Euler angles). If the rotation is described by quaternions, the error is divided by 180.

Unnecessary keys are removed from the f-curves. A key is deemed unnecessary if removing it changes the frame by Max Loc Error (for location f-curves) or Max Rot Error (for rotation f-curves).

![simp-timeline.png](images/3158844688-simp-timeline.png)

This shows the keys on a timeline, before and after simplification.

![simp-fcurves.png](images/348571003-simp-fcurves.png)

And here are the corresponding keys in the graph editor.