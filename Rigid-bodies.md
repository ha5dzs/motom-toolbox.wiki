# The rigid body problem

Sometimes, tracing marker positions themselves is not enough.  For instance, if a single marker is attached to a rod, the system will only determine the location of a singe point, and the rod can be any position going through the marker's coordinate. One solution to that is to use two markers attached to both ends of the rod, and the position of the rod can be calculated from the two coordinates. A plane would need at least three markers, and a simple object like a tetrahedron would need four markers.

However, the problem gets more and more complicated with adding more markers. Also, in most cases the user is interested in the whereabouts of a solid object, as opposed to a handful of coordinates. Provided that the distances between the markers are constant, it is possible to assign a set of markers to a rigid body definition.

Then, the system can be set to track the position and orientation of the rigid body, which can be used for further processing. 

# How to create your own rigid bodies with the toolbox
If you don't want to / can't use NDI's software, you can define a rigid body programmatically. Here is what you need:
* 