# Running SLforge for Simulink

The MATLAB-based tool in `slsf` directory generates random Simulate models 
and uses them in a comparison framework.

## Running from MATLAB
- `cd slsf`
- Edit configurations in `cfg.m`
- Run `sgtest.m` to generate serially or `sgpar` to generate in parallel (requires Parallel Computing Toolbox)  

Tested on `R2015a`, `R2017a` and `R2018a`
Tested in Windows (10) and Linux (Ubuntu 14.04, 15.04, 16.04)

Before running the script you may want to change various configuration parameters located in `cfg.m` file.

## Running from Shell (Linux only)

You can write a shell script which calls `sgtest` or `sgpar`.

Additionally, you may run the Python3 script `slsf.py` which actually calls the `sgtest.m` file. 
Sometimes, Matlab crashes when running the `sgtest.m` directly from Matlab. 
This crash is not reproducible.  
If you run `slsf.py` instead, it detects such crashes and re-opens Matlab and 
run `sgtest.m` file.

There are some configuration options at the top of the `slsf.py` script.

This Python script does not run in Windows, I've not investigated why yet.

## Viewing Reports (for `sgpar` only)

TBD

## Viewing Reports (for `sgtest` only)

After you've generated some models and run test, you can view statistics 
and reports using function `neoreport`. Pass the date from which you want 
to generate reports. Example usage: `neoreport('2016-01-13-00-00-00');`

Note that after `sgtest` completes running, it will suggest that you 
view report by executing the command with appropriate date value set as parameter.

After each run of `sgtest.m`, one Matlab data file containing reports is 
permanently stored in `reportsneo` directory. You can also save all the 
randomly generated models in this directory.