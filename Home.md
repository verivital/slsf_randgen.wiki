# Finding bugs in Matlab/Simulink compiler tool chain using randomized differential testing

In this project, we are developing automated tool to generate random, valid Simulink models which are inputs to the Matlab/Simulink tool chain. Using these inputs in a differential testing framework, our tool automatically finds Simulink tool chain bugs.   

Prototype implementation for Simulink is located under `slsf` 
directory. Check out [how to run the tool](How-to-run).

# Recent News

 - Presented in the students' presentation session and tools demonstration session at [Seventh Summer School on Formal Techniques[http://fm.csl.sri.com/SSFT17/], arranged by Stanford Research Institute (SRI) International, May 2017 
 - Presented demo _Fuzzing Cyber-Physical Systems Development Environments with CyFuzz_ in [HSCC 2017](http://hscc2017.ece.illinois.edu/HSCC2017AcceptedPostersDemos.html)
 - Presented at the 6th Workshop on Design, Modeling, and Evaluation of Cyber Physical Systems (CyPhy'16)
 - [Reproduced bug](https://github.com/verivital/slsf_randgen/wiki/CyFuzz-Reproduced-Bug-in-Simulink)
 - [Sample Models](https://github.com/verivital/slsf_randgen/wiki/Sample-random-models-generated-by-CyFuzz) 

## Contribute

We welcome new contributors! Please check out [getting started guide](Getting-started-with-development). We manage the project in GitHub; please be familiar with different git branches. 

Development branch is `random-generation` where you can find latest code. Stable code can be found in `master`.

### Requirements

- Matlab with Simulink (r2015a). Matlab scripts can be run from either Windows or Linux (as tested so far).

Optional requirements:

 - Python3: if you want to detect crash-bugs. Python2 might not work. Also requires Linux (We have tested the scripts in Ubuntu 14.04+) to run the Python scripts, as we have not tested them in other platforms. 
 - [https://embed.cs.utah.edu/csmith/](Csmith): if you want to generate *custom* blocks (see below for instructions)
 

### Building and installing Csmith (required if you want to create custom blocks using s-functions)

 - Please clone source code from (customized Csmith)[ttps://github.com/shafiul/csmith].
 - To build csmith, follow official doc at https://embed.cs.utah.edu/csmith/
 - If using Ubuntu: You need `m4` library (`apt-get` it)
 - Once built, the Csmith binary is located inside `src` directory.
 - We have to ensure csmith executable and `include` directory is in operating system path (see below). 

### Set up environment variables (in Linux) 

Adding following in your `bash.rc` will add `Csmith` and `Matlab` executables in OS path:

    export CSMITH_PATH=/path/to/csmith
    export PATH=$PATH:/$CSMITH_PATH/src:path/to/matlab/binary
    export C_INCLUDE_PATH=$CSMITH_PATH/runtime
    export CSMITH_HOME=$CSMITH_PATH # Needed for running csmith test driver

