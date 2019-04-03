# Curated Collection of Simulink Models for Model-based Empirical Studies

[Our coprus of public Simulink models](Curated-Corpus-of-Publicly-Available-Simulink-Models)

To benefit empirical studies of model-based cyber-physical systems (CPS) and commercial CPS development tool chains (e.g. Matlab/Simulink), we are developing and maintaining the by-far largest corpus of freely available Simulink models, containing over 1,000 models.

# SLforge: Automatically Finding Bugs in a Commercial Cyber-Physical Systems Development Tool

We are developing automated testing schemes to generate random, valid Cyber-Physical System (CPS) models to use them in differential testing of commercial CPS development tool chains (e.g. the popular MATLAB/Simulink tool chain from The  MathWorks). Our tool SLforge parses modeling specifications from the vendor-provided documentations, and utilizes them to construct valid Simulink models, which can be used for randomized differential testing of Simulink. Our technique has already found 10+ confirmed bugs in the Simulink tool chain.
  
Tool implementation for Simulink is located under `slsf` 
directory. 

# Running the tool

- Check out [Simulink model generator and differential testing](How-to-run).

# Recent News
 - SLforge now supports utilizing many-core parallelization out-of-the-shelf (anonymous contribution)! 
 - Our paper _Automatically Finding Bugs in a Commercial Cyber-Physical System Development Tool Chain with SLforge_ has been accepted in [40th International Conference on Software Engineering (ICSE) 2018](https://www.icse2018.org/);  **[ICSE 2018 Artifacts](ICSE-2018-Artifacts)**
 - Our SLforge poster has received third prize in the ACM Student Research Competition at 40th International Conference on Software Engineering (ICSE) 2018.
 - Presented poster _Understanding and Improving Cyber-Physical System Models and Development Tools_ at the _Doctoral Symposium_ at 40th International Conference on Software Engineering (ICSE) 2018
 - Presented our paper _A Curated Corpus or Simulink Models for Model-based Empirical Studies_ at 4th International Workshop on Software Engineering for Smart Cyber-Physical Systems (SEsCPS), co-located at 40th International Conference on Software Engineering (ICSE) 2018
 - Presented in the students' presentation session and tools demonstration session at [Seventh Summer School on Formal Techniques](http://fm.csl.sri.com/SSFT17/), by Stanford Research Institute (SRI) International, May 2017 
 - Presented demo _Fuzzing Cyber-Physical Systems Development Environments with CyFuzz_ in [HSCC 2017](http://hscc2017.ece.illinois.edu/HSCC2017AcceptedPostersDemos.html)
 - Presented at the 6th Workshop on Design, Modeling, and Evaluation of Cyber Physical Systems (CyPhy'16)
 - [ICSE 2018 Artifacts](ICSE-2018-Artifacts)
 - [Tool demo (video)](https://www.youtube.com/watch?v=NQ4HbYNLWf4) 

# Contribute

We welcome new contributors! Please check out [getting started guide](Getting-started-with-development). We manage the project in GitHub.

# Getting the tool

Use Git to get the latest version and the correct 3rdparty dependencies. 
Please search and install Git and then invoke the followings in a Git command window: 

    git clone https://github.com/verivital/slsf_randgen.git
    cd slsf_randgen
    git submodule init
    git submodule update

## Requirements

- Matlab with Simulink version R2017a. Matlab scripts can be run from either Windows or Linux.

### Optional requirements:

 - Python3: if you want to detect crash-bugs. Python2 might not work. Also requires Linux (We have tested the scripts in Ubuntu 14.04+) to run the Python scripts, as we have not tested them in other platforms. 
 - [https://embed.cs.utah.edu/csmith/](Csmith): if you want to generate *custom* blocks (see below for instructions)
 

### Building and installing Csmith (required if you want to create custom blocks using s-functions)

 - Please clone source code from (customized Csmith)[ttps://github.com/shafiul/csmith].
 - To build csmith, follow official doc at https://embed.cs.utah.edu/csmith/
 - If using Ubuntu: You need `m4` library (`apt-get` it)
 - Once built, the Csmith binary is located inside `src` directory.
 - We have to ensure csmith executable and `include` directory is in operating system path (see below). 

### Set up environment variables (in Linux) 

Adding following in your `bash.rc` will add `Csmith` and `MATLAB` executable in OS path:

    export CSMITH_PATH=/path/to/csmith
    export PATH=$PATH:/$CSMITH_PATH/src:path/to/matlab/binary
    export C_INCLUDE_PATH=$CSMITH_PATH/runtime
    export CSMITH_HOME=$CSMITH_PATH # Needed for running csmith test driver
