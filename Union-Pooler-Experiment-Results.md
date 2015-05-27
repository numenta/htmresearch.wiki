## Experiment 1: Union SDR Overlap

The idea of this experiment is to compare the overlap between the union SDRs that the Union Pooler creates in the case where the Temporal Memory has learned and in the case where it has not.

### Procedure 

Generate a set of sequences of unique SDRs. 

Create a Temporal-Memory-to-Union-Pooler network. 

For training there are two conditions:

1) Control condition: No training at all

2) Experimental condition: Only train Temporal Memory 

Note that this implies the Union Pooler was never trained.

For the test phase, we run Temporal Memory-Union Pooler network once on each sequence with learning off. Afterwards, record a trace of Union SDRs. The control and experimental conditions were run separately, then we compute the overlap (intersection) between the two Union SDR traces.

### Code and Parameters

Parameters used for 2048 cell baseline are [here](https://github.com/numenta/nupic.research/blob/master/union_pooling/union_pooling/experiments/params/union_sdr_overlap/2048_baseline/5_trainingPasses.yaml).

Python script implementation of experiment is [here](https://github.com/numenta/nupic.research/blob/master/union_pooling/union_pooling/experiments/union_sdr_overlap/union_sdr_overlap_experiment.py).

### Results

Minimum union size is 40 (one SDR from TM). Maximum union size is 410 (20% of 2048).
Learning condition’s union size (left) close to non-learning condition (middle). Both conditions oscillate between these bounds growing linearly. Overlap (right) reaches about 120 on average, which is about 29% of maximum overlap.

![2048 Baseline](http://i.imgur.com/YJnqOKy.png?1)
