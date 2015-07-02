# Overview

These experiments explore the feasibility of training both the Temporal Memory and Temporal Pooler simultaneously in a TM-to-TP network. We used the Sensorimotor Capacity Experiment as the test bed, which trains on exhaustive sweeps of the world and tests on random sweeps. The primary measures of performance were Temporal Pooler stability (confusion) and distinctness (confusion).

Initially we explored a number of variations on the basic Sensorimotor Capacity Experiment:
* Vary number of worlds vs. Vary number of elements
* Strict vs. reasonable parameter sets for Temporal Memory and Temporal Pooler
* One pass (simultaneous) learning vs. two pass (TM first then TP) learning
* Regular vs. Slow (slower increments and more repetitions) Temporal Pooler learning 

Given these options, a lot of experiments corresponding to the possible combinations. We generally found:
* Same to worse performance for one pass learning
* Same to improved performance for slow learning 

At this point we decided to focus on Vary Worlds, Reasonable parameter, and Regular TP learning rate.



The experiment code can be found here: https://github.com/numenta/nupic.research/tree/master/sensorimotor/experiments/capacity
