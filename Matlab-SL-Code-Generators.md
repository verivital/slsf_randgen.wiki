Background

* [Matlab Coder vs. Simulink Coder vs. Embeded Coder](http://www.mathworks.com/matlabcentral/answers/12091-difference-between-simulink-coder-embedded-coder-and-matlab-coder)
* [Target environments and applications](https://www.mathworks.com/help/ecoder/gs/target-environments-and-applications.html)

Simulink Coder

* [Simulink Coder: Generate code > build executable > run executable](https://www.mathworks.com/help/rtw/getting-started.html)
* [Mapping of SL blocks to C code](https://www.mathworks.com/help/ecoder/model-patterns-for-c-code.html)

Embedded Coder

Rapid Simulation

> The rapid simulation target lets you run a simulation similar to the generic real-time (GRT) target provided by the Real-Time Workshop. This simulation does not use timer interrupts, and therefore is a nonreal-time simulation environment. The difference between GRT and rsim simulations is that rsim allows you to change parameter values or input signals at the start of a simulation without the need to generate code or recompile. The GRT target, on the other hand, is a starting point for targeting a new processor. [>](http://radio.feld.cvut.cz/matlab/toolbox/rtw/rtw_ug/rsim4.html)

* [About](https://www.mathworks.com/help/rtw/ug/rapid-simulations.html)
* [Example with code](https://www.mathworks.com/help/rtw/examples/using-rsim-target-for-batch-simulations.html)