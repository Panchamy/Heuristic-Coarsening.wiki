# Heuristic Coarsening for Generating Multiscale Transport Networks

## Main Functions
**main_create_network.m** - Generates links and nodes tables from shape files. The shape files are extracted from [http://extract.bbbike.org](http://extract.bbbike.org). For shape files from other sources, you can easily edit the functions inside these script files if the columns are different. This function requires .shp file and a lookup table, if the road type is not numerical. A sample lookup table for Openstreet Maps(OSM) is given in _lookuptable.mat_

**main_coarsening.m** - Generates the links and nodes tables of the multi scale graph. Edit the parameters to get different scales of graphs. Plot the results using plot_network.m function. This requires a weighted network as input and other parameters which is detailed inside the script itself.

## Sample Data
We have pre-run the functions and saved some sample network. 

The Amsterdam shape files in shapefiles folder is used to create _network.mat_ by running main_create_network.m. Then, the main_coarsening.m is run with parameters (study_area = 0, threshold = 1000, iterations = 1000, pruning = 0, constraint_links = 1) to obtain _network-reduction.mat_.  We have also saved a study area example with parameters (study_area = 1, threshold = 1000, iterations = 1000, pruning = 0, constraint_links = 1) in _network-reduction-study-area.mat_

 