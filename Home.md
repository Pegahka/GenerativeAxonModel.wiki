# A Generative Model for Axonal Ramifications - ReadME

This document provides instruction to run a generative axonal model implemented in MATLAB. 

The model creates axonal morphologies based on simple growth steps such as elongation, bifurcation and retraction and
matches statistics of biological data with high accuracy. The code was in particular developed to match
a variety of statistics of thalamocortical arborizations in cat layer 4 and 6 of area 17.

The model is described in detail in Fard Kassraian P, Pfeiffer M, Bauer R. A Generative Growth Model for Thalamocortical Axonal Branching in Primary Visual Cortex. bioRxiv. 2018 Jan 1:288522.



## Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes. See deployment for notes on how to deploy the project on a live system.

### Prerequisites

The code was implemented with MATLAB 2016b, should however be compatible with other versions of MATLAB.
Version 6.9 of the MATLAB Parallel Computing Toolbox should be installed however to run the following code.

```
Give examples
```
### Running the generative model

The model is run in two steps:

During **Step 1**, the parameters of the model are optimized with a Genetic Algorithm.
In particular, this step seeks to minimize the divergence between statistics of the generated axonal morphologies ("florets") and the biological data. 

**Step 2** employs the optimized parameters, and samples from these to generate florets and plot the results and save the relevant statistics.

### Step 1: Optimization of the model

Here, you run the optimization of the model with:

```
compute.m
```

You are prompted to set the following parameters:

* Select one of the different generator models (default is Number 3, for details see below)
* Number of Iterations of the Genetic Algorithm (default is 100)
* Number of florets to generate (default is 500)

For a quick first run, chose 20 iterations of the Genetic Algorithm, and 100 florets.

### Step 2: Generating axonal morphologies and visualization

After compute.m has finished successfully, the next step is to sample from the optimized parameters to generate
axonal morphologies, and plot the results with:

```
graphs.m
```

You are prompted to set the following parameters:

* The number of solutions to plot - here, you set to generate axonal morphologies from the n best
paramter-sets optimized by the GA (e.g. 3, to sample from the 3 best solutions)
* Number of Iterations to build a Confidence Interval (default is 100)

Now, the same number of florets as selected in the compute.m step are generated, relevant plots are created and the statistics are saved in the **out** folder.

### Output files and statistics

Each run of the graphs.m files creates a timestamped folder with the name of the selected model in the "out" folder.
This folder contains the following data:

* Confidence Interval: This folder contains individual floret statistics and segment-length distributions together with the generated confidence interval.
* Convergence: This folder plots the divergence value over the successive iterations of the Genetic Algorithm.
* Optimized parameters: This folder contains the parameters optimized with the Genetic Algorithm, and the respective divergence values per Genetic algorithm generation.
* perfloret: This folder contains the individual floret statistics, such as the asymmetry value calculated per axonal morphology.
* Segment-length distribution: This folder contains visualizations of the generated segment-length distribution, calculated by taken all generated axonal morphologies into account.

### Details on Model Parameters


