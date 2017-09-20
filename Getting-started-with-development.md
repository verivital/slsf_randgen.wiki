# Getting help
If you run into problems please [comment here](https://github.com/verivital/slsf_randgen/issues/8).

# VMware Image

If you have a VMware Image (cf.zip) of this project:
* Unzip the file
* Download [VMware Workstation Player](http://www.vmware.com/products/player/playerpro-evaluation.html) (search in Google if the link doesn't work) 
* Open VMware and click "Open a Virtual Machine". Then browse to the path where you unzipped the project file and select it.
* You should now be able run the VMware image. Password is `a`

## Project location

When you run the VMware image, you'll be given a Ubuntu work environment. The project files are located in "/home/cyfuzz/workspace/slsf_randgen/" directory.

## Running Matlab

Open up a terminal (`ctrl + t`) and type `matlab`. This will open up Matlab, given it has been installed correctly in the VM. UTA students: you need to be connected to university network otherwise Matlab (version 2015a) won't be able to validate license. If you're working from home connect using VPN. Newer Matlab versions wont require using VPN, you can sign in using your MathWorks account.

# Updating Source code
This project is managed using Git. Since we're constantly updating source code, it's expected that you'd also want to update your source code frequently. If you're familiar with Git, you just need to checkout the `random-generation` branch and pull it. If you're not familiar, [here is a quick tutorial by me](http://www.slideshare.net/banglacity3/hello-git)

## Users of VMware image

You already have Git installed. Open up a terminal and type following command to go to the project directory:

    cd ~/workspace/slsf_randgen

Running following command will download the latest source code, but will not change your local copy. This way you know which files got updated since you last issued this command:

    git fetch origin

Now to make apply the updates to your local copy, run following command. Note that this will fail if you've made changes that conflict with the repository _(as expected from Git)_

    git pull


# Simulink/Stateflow Generator

All files for Simulink/Stateflow (model) generator are located in `slsf` directory.

## CyFuzz phase implementations

Run `sgtest.m` (by opening Matlab and typing `sgtest` in Matlab command window) to run the generator which creates models and also compares them. Check-out our [CyPhy paper](http://ranger.uta.edu/~csallner/papers/Chowdhury16CyFuzz-abstract.html) for understanding what this script does. This script runs all five "phases" of the CyFuzz framework.    

### Select Blocks and Connect Ports

These phases are implemented in the `simple_generator` class. An *instance* of this class is created for every random model you ask to create in the `sgtest` script. Then again, any instance of this class represents (contains all data structures necessary) a Simulink model in a particular hierarchy level only. This means, if a top-level model has 2 child-models in total, three instances of this class will be created.

### Fix Error

This phase is implemented in the `simulator` class.

### Signal Logging

Once a random model has been generated successfully (i.e. a valid model could be generated), the `simple_generator` class calls the `difftester` class.

This class simulates/executes the random model varying simulation modes, optimization flags etc. It also records all simulation results (aka *logged signals*) for each of the different simulation mode/optimization combination.

### Comparison

Once simulation results are available, the `difftester` class uses the `comparator` class to actually compare all the simulation results, thus looking for dissimilarities.

## Classes

* `cfg`. Contains all of the configuration options, many of which is used by the `sgtest.m` script. Experiment with various options and save the file before running `sgtest.m`
* `simple_generator` (literally) generates one random Simulink model at the topmost hierarchy level (i.e. root model). Note that this model may be an invalid one. The class uses `simulator` class to simulate the model and fix many errors in the random generated model ("Fix Errors" phase). If a valid model could be generated, next this class calls an instance of the `difftester` class to pass the model in the differential testing framework. Subclass `hier_generator` is used to generate child models whereas `simple_generator` is used to create top-level models.
* `blockchooser` Determines which blocks to include in a random model. This class is used by the `simple_generator` class to randomly select blocks for a model, respecting user configuration (`cfg.m` file). Sub-classes are `subsystem_block_chooser` (among many others) which selects blocks for a subsystem (child model).
* `singleresult`. Contains various information regarding a single random-model generation.
