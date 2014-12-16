# Experiment setup and validations

1.   Setup experiment.
2.   Generate sequence for each world, of length numElements^2.
     Exhaustive sweep through elements.
3.   Train temporal memory, two sweeps for each world. TM learning enabled. TP learning disabled.
     TM # synapses and segments grow until about halfway through training (first sweep). Then stop growing.
     TP # connections per column stay the same throughout.
     TM bursting until about halfway through training, then intermittent predictions.
     TP active columns keep changing, following sweep pattern (repeated sensory input causes the same TP active columns.)
4.   Train temporal pooler, one sweep for each world. TM and TP learning enabled.
     TM: all correct predictions, no extra.
     TM # synapses and segments don't change.
     At start of each world, TP # connections per column grow for a few steps and then stop (?).
     As soon as TM correctly predicts, TP changes active cells and stays fixed from then on.
     TP: Different active cells for different worlds.
5.   Test, random exploration sequence for each world, of length numElements^2, divided up into 4 separate subsequences (with resets in between). TM and TP learning disabled.
     TM # synapses and segments don't change.
     TP # connections per column don't change.
     As soon as TM correctly predicts, TP changes active cells and stays fixed from then on.
     TP: Different active cells for different worlds.
     Stability confusion matrix and distinctness matrix match manual comparisons.
     Final metrics table matches confusion matrices.