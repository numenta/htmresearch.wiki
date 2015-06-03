## Experiment 1: Union SDR Overlap

The idea of this experiment is to compare the overlap between the union SDRs that the Union Pooler creates in the case where the Temporal Memory has learned and in the case where it has not.

### Procedure 

Generate a set of sequences of unique SDRs. 
Create a Temporal-Memory-to-Union-Pooler network. 

For training there are two conditions:

1) Control condition: No training at all

2) Experimental condition: Only train Temporal Memory 

Note that this implies the Union Pooler was never trained.

For the test phase, we run Temporal Memory-Union Pooler network once on each sequence with learning off. We verified that there are no bursting columns in the Temporal Memory during this phase, i.e., the sequences were learned completely. Afterwards, record a trace of Union SDRs. The control and experimental conditions were run separately, then we compute the overlap (intersection) between the two Union SDR traces.

### Code and Parameters

To obtain a baseline we used the simplest set of parameters. Specifically predictedActiveOverlapWeight was set to 0.0 to have no effect and the decay of cell poolingActivation was turned off. The full parameter set used for the 2048 cell baseline can be found [here](https://github.com/numenta/nupic.research/blob/master/union_pooling/union_pooling/experiments/union_sdr_overlap/params/2048_baseline/5_trainingPasses.yaml).

Python script implementation of experiment is [here](https://github.com/numenta/nupic.research/blob/master/union_pooling/union_pooling/experiments/union_sdr_overlap/union_sdr_overlap_experiment.py).

### Results

#### Baseline: 2048 columns, 8 cells per column
Minimum union size is 40 (one SDR from TM). Maximum union size is 410 (20% of 2048).
Learning condition’s union size (left) close to non-learning condition (middle). Both conditions oscillate between these bounds growing linearly. Overlap (right) reaches 126 on average, which is about 30% of maximum overlap.

![2048 Baseline](http://i.imgur.com/YJnqOKy.png?1)

Direct link to plot image [here](http://i.imgur.com/YJnqOKy.png?1)

#### 2048 Columns, 32 Cells per column
Same as the previous experiment with 32 cells per column. Overlap (right) reaches 112.5 on average, which is about 27% of maximum overlap.

![2048 32 Cells per Column](http://i.imgur.com/IoDvDJ1.png)

Direct link to plot image [here](http://i.imgur.com/IoDvDJ1.png)

## Experiment 2: Union SDR Capacity

The idea of this experiment is to explore the limits of the distinctness of Union Pooler's union SDR.

### Procedure 

Generate a set of sequences of unique SDRs. 
Create a Temporal-Memory-to-Union-Pooler network. 

For training run the Temporal Memory only on all the sequences with learning on. Perform two training passes of all the sequences.

For the test phase, run Temporal Memory-Union Pooler network once on each sequence with learning off. At the end of each sequence, records the current Union SDR from the Union Pooler. The measure is based on the overlap (AKA distinctness confusion) between two Union SDRs from the recorded set. More specifically, we take the average overlap across each unique tuple in the recorded set of Union SDRs. 

### Code and Parameters

The parameter sets were based on Experiment 1's. The sequence length was 13 to ensure that the Union Pooler capacity limit of 20% was reached. The exact parameter files can be found [here](https://github.com/numenta/nupic.research/tree/master/union_pooling/union_pooling/experiments/capacity/params).

Python script implementation of experiment is [here](https://github.com/numenta/nupic.research/blob/master/union_pooling/union_pooling/experiments/capacity/capacity_experiment.py).

### Results


