## BVH and FBX Retargeter ##

The BVH and FBX Retargeter is an add-on for Blender 3.0 and later. Its purpose is loading animations from BVH or FBX files to a given armature, and editing these animations in various useful ways.It is an updated version of the MakeWalk add-on which I developed as part of the MakeHuman team.

The BVH and FBX Retargeter can be downloaded from the following locations:

### Links to download pages ###

[Stable version 5.2.0](https://www.dropbox.com/scl/fi/sl5vlvnc5xza4bpi71kad/retarget_bvh-5.2.0.zip?rlkey=sn3bkdsn77eryl5qxzu1y16gt&st=bfdpizvg) 

[Previous releases](Previous_releases)

[Git repository](https://github.com/Diffeomorphic/retarget_bvh)

[Development version as a zip file](https://github.com/Diffeomorphic/retarget_bvh/archive/refs/heads/master.zip)

[Stand-alone documentation](https://www.dropbox.com/scl/fi/vwu6qatiq1vtscf7508eb/retarget_bvh_wiki.pdf?rlkey=a4923d1kcm1qanxga9tu1vbxn&st=vagjam9z)

[Bug tracker](https://bitbucket.org/Diffeomorphic/import_daz/issues?status=new&status=open)


### Documentation/Tutorials ###

* [A first example](A_First_Example)
* User Interface
    * [Main](BVH_Main_Panel)
        * [Load And Retarget](Main_Load_And_Retarget)
        * [Load BVH File](Main_Load_BVH_File)
        * [Debug](Main_Debug)
        * [Options](Main_Options)
    * [Edit Actions](Edit_Actions)
    * [Source Armature](Source_Armature)
    * [Target Armature](Target_Armature)
    * [T-Pose](T_Pose)
    * [Actions](Actions)
    * [Animation Layers](http://diffeomorphic.blogspot.com/2025/07/animation-layers.html)
* [Errors And Corrective Actions](Errors_And_Corrective_Actions)
* [Defining The Target Rig Manually](Defining_The_Target_Rig_Manually)
* [Where to find BVH files](Where_to_find_BVH_files) 
* [How retargeting works](How_retargeting_works)
* Scripting
    * [List of operators defined by the BVH Retargeter](List_of_operators_defined_by_the_BVH_Retargeter)

**Note.** by Alessandro

The bvh retargeter does not handle bone translations, except for the hip bone. This is a known limitation so animations including bone translations cannot be retargeted.

Make sure you have "Blender BVH" and "Native FBX" disabled in the addon preferences, as those never worked fine.

blender > preferences > addons > bvh retargeter

<img width="221" height="456" alt="native-fbx" src="https://github.com/user-attachments/assets/3df7d861-b334-423d-9857-200d07be4316" />
