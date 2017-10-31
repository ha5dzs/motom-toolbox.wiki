I have added a few primitive data visualisation functions, mainly for the purpose of debugging. They are relying on Matlab's plot engine, which is not the fastest. The intended typical use is to sporadically monitor a couple of frames while collecting data, or to review an individual trial. **IMPORTANT: the figure handle is hard-coded to be 1. If you plot this repeatedly, it will always update figure 1 instead of opening new figures all the time.**
### `optotrak_plot_marker_status( position3d_as_array )`
This function only works with a single frame of data. A single row of X-Y-Z triplets are accepted. Green means that the marker is visible, and blue means that the marker is not visible by the cameras. It takes about a second for the figure to appear.

### `optotrak_plot_marker_positions( position3d_array )`
This function accepts a single frame 1-by-(N\*3) data for N markers, with the coordinates stored in X-Y-Z triplets. It will plot the coordinates of the markers with colourful dots. The marker number is written inside the dot.  
When you want to plot a trial, this function also accepts an M-by-(N\*3) matrix (which corresponds to M frames of data of N markers in X-Y-Z triplets), and it will plot lines. The end of the line is indicated with the position markers.  
There is a hard-limit of 50 markers to be displayed (even at 16 markers or so, a 10 second trial looks like spaghetti).  
You can view the recorded positions in 3D, using the rotate function in the Matlab plot window. 