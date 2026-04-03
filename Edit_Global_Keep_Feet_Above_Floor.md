## Keep Feet Above Floor ##

With the plane selected and the armature active, press Keep Feet Above Floor. Exclude meshes from the scene to improve performance.

![above-plane.png](images/3842406095-above-plane.png)

At all frames where the foot and toe bones were below the plane, the hip is moved to keep the lowest foot or toe bone on the plane. If no plane is selected, the feet are kept above the XY-plane (Z = 0) instead.

![is-above.png](images/521667725-is-above.png)

The algorithm keeps the foot and toe bones above the plane, but the meshes may still have vertices that are below it. The MHX rig has three special marker bones on each foot, marking the location of the toe, ball and heel. They are located on the MHX Tweak layer.

![markers.png](images/2834101772-markers.png)

Move the marker bones in edit mode to the bottom of the toe, ball and heel meshes. Now Keep Feet Above Floor keeps the lowest marker on the floor instead, making sure that the mesh never penetrates the plane.

![marked.png](images/1776187569-marked.png)