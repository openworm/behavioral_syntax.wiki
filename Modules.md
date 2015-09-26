###A) Discretization:
1. this is where the transformation of the data from analog to digital takes place. 
2. the main functions are kmeans.py for obtaining the most significant postures(to serve as templates), posture_sequence.py for converting a sequence of worm shapes to their closest matching template posture
3. that's all for now, but much more will be added:
  * i) tests for frame sparsity: ideally gaps between frames will be few and far between where a gap is defined as
                             a frame that can't be interpolated.
  * ii) other distance metrics: tangent angle distance is only one metric to be considered. But, there are    
                            others such as dynamic time warping, cosine distance, euclidean distance...etc.
  * iii) pause detection: this is useful as pauses are a special kind of in-activity. Data without labels are   useless so
                      if we can detect sleep for example...that would be very useful. 
   *iv) clustering methods: The only method for clustering that was used so far was K-Nearest Neighbors. But, other            
                        approaches might be useful.

2. Kinematics:
a) this folder contains all the functions required for representing and analyzing motion using different representations such as the euclidean representation, eigenworm representation, or harmonic functions. My overall philosophy as stated in the introduction of the wiki is that a combination of analog and discrete representations will ultimately prove to be useful, not one or the other. 
b) currently this contains velocity.py which is mainly used for describing velocity, speed and location in real-time. Some of these functions might duplicate what has been done in movement_validation but these tasks. 
