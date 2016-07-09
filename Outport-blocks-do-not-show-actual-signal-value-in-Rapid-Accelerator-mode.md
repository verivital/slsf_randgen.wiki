When simulating [this model](https://www.dropbox.com/s/1xg6ku6iwfe8x16/Example.zip?dl=0) in Rapid Accelerator mode, _Outport_ blocks connected to the _For Each_ block does not reflect actual simulation values (always contain 0). Interestingly, if an [Outport](http://www.mathworks.com/help/simulink/slref/outport.html) block is connected to any other block (say the _Constant_ block) it (the Outport block) shows actual simulation value.

The model originally appears in a [bug report](http://www.mathworks.com/support/bugreports/1216088). The model has a For Each block inside which another subsystem block with a _Trigger_ block appears. 

I've used the `sim ` command to capture values of the Output port.

    simOut = sim('top', 'SimulationMode', 'rapid');
    yOut = simOut.get('yout');
    yOout.signals

## Setup

 - Matlab 2015a
 - Windows/Linux
 - Rapid Accelerator Mode

## Observations

 - According to [this](http://www.mathworks.com/help/simulink/ug/designing-your-model-for-effective-acceleration.html#brdcu1i-1) Mathworks documentation, Scope and Viewer blocks will not work in Rapid Accelerator mode (when invoked from the command line which is our case). However, no special note is provided for Outport blocks.

 - Another thing noticed is when we enable [Signal Logging](http://www.mathworks.com/help/simulink/ug/configuring-a-signal-for-signal-logging.html) for the model and log signals, then the Outport blocks also give correct values (both in signal logging variable `logsout` and output variable `yout` of the model)

 - If we remove the _Trigger_ blocks from both of the _Subsystem_ and _Model Reference_ blocks, then we start getting values for the Outport block.

## Conclusion

I'm not sure whether this is a problem related to the specific model (For Each block and Trigger block) or a problem related to the Outport block. This only happens when simulating in the Rapid Accelerator mode. To clarify, I've asked question on Matlab Answers forum on June 9, but no one has answered it yet.

CC says: Can you add a link to the forum question you asked?
[Here is the link](http://www.mathworks.com/matlabcentral/answers/288954-outport-blocks-do-not-show-actual-signal-value-in-rapid-accelerator-mode)

## Resources
 - [Various Limitations and facts of Rapid Accelerator mode](http://www.mathworks.com/help/simulink/ug/designing-your-model-for-effective-acceleration.html)
 - [Referenced model simulation modes](http://www.mathworks.com/help/simulink/ug/referenced-model-simulation-modes.html)
 - [Details on all three simulation modes](http://www.mathworks.com/help/simulink/ug/how-the-acceleration-modes-work.html)
 - [About Model Execution](http://www.mathworks.com/help/rtw/ug/about-model-execution.html#f17854)

