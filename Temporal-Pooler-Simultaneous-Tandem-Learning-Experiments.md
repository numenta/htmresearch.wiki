# Overview

These experiments explore the feasibility of training both the Temporal Memory and Temporal Pooler simultaneously in a TM-to-TP network. We used the Sensorimotor Capacity Experiment as the test bed, which trains on exhaustive sweeps of the world and tests on random sweeps. The primary measures of performance were Temporal Pooler stability (confusion) and distinctness (confusion).

Initially we explored a number of variations on the basic Sensorimotor Capacity Experiment:
* Vary number of worlds vs. Vary number of elements
* Strict vs. reasonable parameter sets for Temporal Memory and Temporal Pooler
* One pass (simultaneous) learning vs. two pass (TM first then TP) learning
* Regular vs. Slow (slower increments and more repetitions; 3x and 10x) Temporal Pooler learning 

Given these options, a lot of experiments corresponding to the possible combinations. We generally found:
* Same (for vary worlds) to worse (for vary elements) performance for one pass learning
* Same (for vary worlds) to improved (for vary elements) performance for slow learning 

At this point we saw that the reasonable parameters with one pass learning gave reasonable performance so we decided to focus on Vary Worlds, Reasonable parameter, and Regular TP learning rate. Next, we report some more target experiments assessing tandem learning.

## Temporal Pooler Stability Experiment
Question: Does the Temporal Pooler representation become stable in 2 training repetitions?

Experiment parameters: One pass learning, 2 worlds x 10 elements, Reasonable TM-TP params

Results: The TP representation doesn't become stable in 1 training pass, but did after two (pictured)

![Exp 1](http://i.imgur.com/V4yyI3M.png)

Direct link to plot image [here](http://i.imgur.com/V4yyI3M.png)

## Distinctness Scalability Experiment
Question: Will two repetition tandem learning fail if there are many worlds?

Experiment parameters: Vary worlds, reasonable TM-TP params

Results: Two-repetition one-pass learning works acceptable and comparably to earlier results in terms of distinctness

![Exp 2](http://i.imgur.com/YEOKN4z.png)

Direct link to plot image [here](http://i.imgur.com/YEOKN4z.png)

The code for the experiments described on this page can be found here: https://github.com/numenta/nupic.research/tree/master/sensorimotor/experiments/capacity
