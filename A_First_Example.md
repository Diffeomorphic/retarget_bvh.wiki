## A First Example ##

Select the armature and press Load And Retarget.

![020 LAR.png](images/1751906375-020_LAR.png)

A file selector appears. Select the BVH file that you want to retarget and press Load And Retarget.

![030 load.png](images/160261505-030_load.png)

After a while the animation is loaded and the character moves. Note the keyframes in the timeline.

![040 walk.png](images/1044047482-040_walk.png)

### Performance ###

Loading an animation to a high-poly character can take quite a long time, because the scene is updated after each frame that is loaded. You can speed up the loading considerably (typically by a factor of ten or more) if you put all meshes in a separate collection which is excluded from the scene when the animation is loaded. In this case, the meshes don't belong to the scene at load time and don't have to be updated. The DAZ importer automatically creates a separate collection for the meshes to make it easy to exclude them from the scene.

Thus the preferred workflow is as follows. The armature belongs to one collection (Emiyo), and all meshes to another (Emiyo Meshes).

![210 mesh.png](images/458707626-210_mesh.png)

Exclude the meshes from the scene by unchecking the check box in the outliner. The meshes disappear from the viewport and only the armature remains.

![220 hidden.png](images/2811177818-220_hidden.png)

Now press Load And Retarget to load the animation.

![230 loaded.png](images/3461584508-230_loaded.png)

After a short time (perhaps 1/10 of the time needed to load the animation with meshes) the animation for the armature is loaded.

![240 unhidden.png](images/3871107298-240_unhidden.png)

Finally reselect the mesh collection in the outliner.