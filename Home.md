# Heuristic Coarsening Framework for Generating Multiscale Transport Networks

This work is done as part of the Ph.D. work in the Delft University of Technology. The project is funded by the EU Horizon 2020 SETA project under the grant agreement no: 688082. This repository provides the MATLAB code to create a directed graph from the shape files and also create the multiscale graphs using heuristic coarsening.

## Main Functions

There are two script files and various functions in the library. We explain the two script functions here:

**main_create_network.m** - Generates links and nodes tables from shapefiles. The shapefiles are extracted from [BBBike](http://extract.bbbike.org). For shapefiles from other sources, you can easily edit the functions inside these script files if the columns are different. This function requires .shp file and a lookup table if the road type is not numerical. A sample lookup table for Openstreet Maps(OSM) is given in _lookuptable.mat_

**main_coarsening.m** - Generates the links and nodes tables of the multi-scale graph. Edit the parameters to get different scales of graphs. Plot the results using plot_network.m function. This requires a weighted network as input and other parameters which are detailed inside the script itself.

The MATLAB code is provided as a git repository found [here](https://github.com/Panchamy/Heuristic-Coarsening).

## Sample Data
We have pre-run the functions and saved some sample network. The shape files for Amsterdam network in [shapefiles](https://github.com/Panchamy/Heuristic-Coarsening/tree/master/shapefiles) folder is used to create _network.mat_ by running main_create_network.m. 

main_coarsening.m is run to obtain _network-reduction.mat_ with the following parameters: 
* flag_study_area = 0, threshold = 1000, iterations = 1000, pruning = 0, constraint_links = 1 

We have also saved a study area example in _network-reduction-study-area.mat_ with the following parameters:
* flag_study_area = 1, threshold = 1000, iterations = 1000, pruning = 0, constraint_links = 1 

An example where all the intersections are preserved is also given in _network-reduction-intersection.mat_ which used the following parameters:
* flag_intersection = 1, threshold = 0, iterations = 1000, pruning = 0, constraint_links = 1 

## How to Run
Run the script file _main_coarsening.m_, if you want to use the provided sample shapefiles of Amsterdam. You can edit the parameters inside this script. Run _main_create_network.m_ first, if you want to use your own shapefiles. Check if the shapefile inside the script file points to the right folder. Then run _main_coarsening.m_.

## Usage Policy

If you are using this MATLAB library, kindly cite the following paper:
https://ieeexplore.ieee.org/document/8701619

@article{krishnakumari2019heuristic,
  title={Heuristic Coarsening for Generating Multiscale Transport Networks},
  author={Krishnakumari, Panchamy and Cats, Oded and van Lint, Hans},
  journal={IEEE Transactions on Intelligent Transportation Systems},
  year={2019},
  publisher={IEEE}
}

If you are using the shapefiles, acknowledge the map @ Openstreet Maps Contributors extracted from [Bbike](http://extract.bbbike.org).

## Contact

If you have any queries regarding the code, send me an email @ P.K.Krishnakumari@tudelft.nl.

 