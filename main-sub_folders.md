###A) Discretization:
1. this is where the transformation of the data from analog to digital takes place. 
2. the main functions are kmeans.py for obtaining the most significant postures(to serve as templates), posture_sequence.py for converting a sequence of worm shapes to their closest matching template posture
3. that's all for now, but much more will be added:
  * tests for frame sparsity: ideally gaps between frames will be few and far between where a gap is defined as
                             a frame that can't be interpolated.
  * other distance metrics: tangent angle distance is only one metric to be considered. But, there are    
                            others such as dynamic time warping, cosine distance, euclidean distance...etc.
  * pause detection: this is useful as pauses are a special kind of in-activity. Data without labels are   useless so
                      if we can detect sleep for example...that would be very useful. 
   * clustering methods: The only method for clustering that was used so far was K-Nearest Neighbors. But, other            
                        approaches might be useful.

###B) Kinematics:
1. this folder contains all the functions required for representing and analyzing motion using different representations such as the euclidean representation, eigenworm representation, or harmonic functions. My overall philosophy as stated in the introduction of the wiki is that a combination of analog and discrete representations will ultimately prove to be useful, not one or the other. 
2. currently this contains velocity.py which is mainly used for describing velocity, speed and location in real-time. Some of these functions might duplicate what has been done in movement_validation but these tasks. 
3. Eventually, this will move away from description towards qualitative and quantitative analysis. 
4. As much as possible I will try to avoid duplicating the work done in movement_validation.

###C) Visualization:
1. This contains a lot of visualization tools that are frequently used such as grid_plot for plotting a grid of plots, view_postures.py for plotting a sequence of postures of interest in particular, or posture_mds_view.py for viewing the distance between postures using multi-dimensional scaling. 
2. More tools will be added in the near future especially with respect to visualizing grammars.

###D) Ngrams:
1. This contains all the tools required for building n-gram models. 
2. I think this will later be renamed to Markov Models when Hidden Markov Models are added. I think HMMs might be a good idea because the behavioral state, subspecies classification, and environment are in general what are unknown and what we wish to infer from locomotion behavior. 

###E) Utilities:
1. This contains basic tools that are frequently used throughout the code base and they serve to avoid boilerplate code. 
2. Utilities, as it is, requires a lot of revision in my opinion. 

###F) ipython_notebooks:
1. This contains workbooks of independent data analysis ideas and the main work flow. So it serves two purposes.
2. The main purpose is to show how the functions are meant to be used in practice.
3. The second purpose is to discover un-used tools that may serve to discover new relationships in C. Elegans locomotion. Multidimensional Scaling is a small example of this. It may have been used by Andre Brown but it doesn't exist in his original code base.