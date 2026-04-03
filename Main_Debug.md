## Debug ##

These four buttons are mainly for trouble-shooting problems, by dividing the retargeting process into separate steps.

![debug.png](images/3577209565-debug.png)

* Retarget Selected To Active: Retarget the animation of the selected (source) armature to the active (target) armature.
* Rename Selected From Active: Rename and rescale the bones of the selected (source) armature to match the active (target) armature.
* Load And Rename BVH File: Load a BVH file and rename the bones to match the active armature.
* Retarget Renamed To Active:

Connections

* Load And Retarget = Load And Rename BVH File + Retarget Selected To Active
* Load And Rename BVH File = Load BVH File + Rename Selected From Active.



### Rename Selected From Active ###

![rename-sfa.png](images/415112502-rename-sfa.png)
 
Select the target armature (the armature to which we want to retarget the animation, and make sure that source armature is also selected (the armature with the BVH animation, loaded with the Load BVH File button). Press Rename Selected From Active.

![rename options.png](images/3285808032-rename_options.png)

The options in the pop-up menu have the same meaning as in the Load And Retarget button.

![load and rename.png](images/2729703855-load_and_rename.png)

All bones of the source armature have been renamed to standard names and the armature has been scaled to the size of the target armature.

### Load And Rename BVH File ###

This button combines the two previous buttons.

![load and rename 2.png](images/1323021788-load_and_rename_2.png)

With the final target armature selected, press Load And Rename BVH File (.bvh).

![410 LAR options.png](images/1395349076-410_LAR_options.png)

Choose the bvh file in the file selector. The options are the same as for [Load And Retarget](Main_https:__bitbucket.org_Diffeomorphic_retarget_bvh_wiki_Main_Load_And_Retarget).

![load and rename.png](images/2729703855-load_and_rename.png)

The animation is now imported at the right size and with standard bone names.

### Retarget Selected To Active ###

The source armature is the rescaled and renamed armature with the bvh animation, and the target armature is the armature with meshes that will receive the animation.

![retarget-sta.png](images/172113573-retarget-sta.png)

With the source armature selected and the target armature active, press Retarget Selected To Active.
A pop-up appears.

![retarget-sta-options.png](images/1946025805-retarget-sta-options.png)

The target armature now conforms with the source armature as far as the different body statures allow.

![520 retargeted.png](images/1675867505-520_retargeted.png)