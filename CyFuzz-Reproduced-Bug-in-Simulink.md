# CyFuzz reproduced a confirmed bug in Simulink's Rapid Accelerator mode

Current prototype implementation for Simulink found a comparison error/candidate bug for Simulink’s Rapid Accelerator mode in version R2015a. In an experiment to generate hierarchical models similar to problematic models as reported in MathWork’s publicly available bug reports, CyFuzz generated the model and detected comparison error. While our initial investigation suggested that we found a new bug, later we learned that it was reproduction of an older bug (from correspondence with  MathWorks’ support). However, we independently reproduced a bug that was crucial enough that it got fixed in later versions.

Top level model (Simulink models [here](https://mavspace.uta.edu/people/c/ch/chowdhurys/cyfuzz/reproduction.zip)):

![Top level model](http://shafiulazam.com/cyfuzz/r_top.png)

**[CyFuzz Home Page](http://http://shafiulazam.com/cyfuzz)**