## Loop F-Curves ##

Create a loop of the action between two selected time markers, by blending the keyframes in the beginning and end of the loop. This is useful e.g. to create walk and run cycles for games. For good results, the poses at the beginning and end of the selected region should be similar.

![loop-markers.png](images/2753959079-loop-markers.png)

Here is a run animation for Emiyo. The poses at frames 4 and 25 are similar, so we set markers at these frames and make sure that both are selected. 

![loop options.png](images/1532821322-loop_options.png)

The options for Loop F-Curves are:

* Blend Range: The number of keyframes used for blending.
* Loop In Place: Remove the X and Y components of the root bone’s location.
* Delete Outside Keyframes: Remove keyframes not between the selected markers.
* Simplify F-Curves: Remove unnecessary keyframes after looping.