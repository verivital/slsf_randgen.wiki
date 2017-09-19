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


# Source code structure: Simulink/Stateflow generator

All files for Simulink/Stateflow (model) generator are located in `slsf` directory.

Run `sgtest.m` (by opening Matlab and typing `sgtest` in Matlab command window) to run the generator which creates models and also compares them. Check-out our [CyPhy paper](http://ranger.uta.edu/~csallner/papers/Chowdhury16CyFuzz-abstract.html) for understanding what this script does. This script runs all five "phases" of the CyFuzz framework.    

Other files in this directory:

* `cfg.m` has all the configuration options for `sgtest.m` script. Experiment with various options and save the file before running `sgtest.m`
* `simple_generator.m` contains the class `simple_generator`. This class is responsible for generating one single random model using it's various member functions. Once this is done, the class uses `simulator` class to simulate the model and fix many errors in the random-generated model ("Fix Errors" phase).
