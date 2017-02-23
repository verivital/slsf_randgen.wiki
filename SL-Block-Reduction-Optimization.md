Sometimes, block(s) are removed when simulating (or code generating) as an optimization strategy. 

E.g. If you create an algebraic loop and does not connect output of the algebraic block to any sink, Simulink will throw this error:

> All blocks in block diagram 'untitled' are either virtual or have been removed by block reduction optimization. This means that this diagram is effectively empty. Note that for code generation, block reduction optimization removes all diagram branches terminating in sink blocks that do not participate in code generation, for example, Display blocks when the MAT-file logging option on the Code Generation > Interface pane is not selected for the model

**Which sink blocks don't participate in code generation?**
We may NOT want to use those blocks in random-generated models.

## Signal Logging
If using signal logging, then the algebraic loop gets detected.