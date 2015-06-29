## Experiment 1: Union SDR Overlap

The idea of this experiment is to compare the overlap between the Union SDRs that the Union Pooler creates in the case where the Temporal Memory has learned and in the case where it has not.

### Procedure 

Generate a set of sequences of unique SDRs. 
Create a Temporal-Memory-Union-Pooler network. 

For training there are two conditions:

1. Control condition: No training at all

2. Experimental condition: Only train Temporal Memory 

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

The idea of this experiment is to explore the limits of the distinctness confusion (based on overlap) of the Union Pooler's union SDR. How much do these pooled representations overlap for different sequences? We also want to see, on average, if the overlap between the Union SDRs of two _different_ learned sequences is less than the overlap between the Union SDR of a learned sequence and that of an unlearned sequence. This would demonstrate that Union SDRs of different sequences are farther apart than the learned and unlearned Union SDRs of the same sequence (on average).

### Procedure 

Generate a set of sequences of unique SDRs. 
Create a Temporal-Memory-Union-Pooler network. 

For training run only the Temporal Memory on each sequence with learning on. Perform two training passes on each sequence with resets after each sequence presentation.

For the test phase, run Temporal Memory-Union Pooler network once on each sequence with learning off. At the end of each sequence, we record the current Union SDR from the Union Pooler. Afterwards we compute the distinctness confusion of the recorded set of Union SDRs. This is the average, across every unique 2-tuple of Union SDRs in the set, of the overlap between a pair of Union SDRs from the recorded set. 

We checked that two conditions held during the test phase: 1) the number of bursting columns in TM was 0 on average and 2) the number of active cells in TM on average equaled to the number of active columns (i.e., one cell per column)

### Code and Parameters

The parameter sets were based on Experiment 1's. The sequence length was 13 to ensure that the Union Pooler capacity limit of 20% was reached. The exact parameter files can be found [here](https://github.com/numenta/nupic.research/tree/master/union_pooling/union_pooling/experiments/capacity/params).

Python script implementation of experiment is [here](https://github.com/numenta/nupic.research/blob/master/union_pooling/union_pooling/experiments/capacity/capacity_experiment.py).

### Results

Recall in experiment 1, the max overlap was 126 on average. We found that the distinctnesses for different sequences were lower that this on average. Note that the x-axises in the plots below are on a logarithmic scale and the apparent growth in slower than what might appear at first glance.
From the 1024 to the 2048 condition the overlap essentially doubles. Although the max distinctness grows with increased amounts of sequences the confidence intervals about the mean remain tight.

#### 1024 columns, 8 cells per column

![1024; 8 Cells per Column](http://i.imgur.com/NcWEODy.png)

Direct link to plot image [here](http://i.imgur.com/NcWEODy.png)

#### 2048 columns, 8 cells per column

![2048; 8 Cells per Column](http://i.imgur.com/7uSTCLw.png)

Direct link to plot image [here](http://i.imgur.com/7uSTCLw.png)

## Experiment 3: Union Pooler Variation Robustness

The goal of this experiment is to characterize the robustness of the Union Pooler to various amount of variations or perturbations in the input data stream. We also want to explore the trade-off between the Union SDR remaining stable to noise, yet still being responsive to situations where the entire sequence being shown does change. 

### Procedure 

Data: Sequences generated from an alphabet. Each pattern is different across all sequences.

Train Phase: Train TM-UP network on sequences for some number of repetitions. Then train a KNN Classifier on the output of Union Pooler during the presentation of a single sequence. Here the classifier learns to associate each Union SDR output during the sequence presentation with the same class label of the particular sequence.

Test phase: For a number of test presentations, select one of the sequences randomly. For each presentation of an element in the sequence there is a chance that the next pattern in the sequence is not shown. Specifically, the following perturbations may occur:

  1. Substitute the expected pattern with another pattern randomly selected from all alphabet patterns

  2. Skip over the expected pattern and present the next pattern in the sequence

  3. Add in a pattern randomly selected from all alphabet patterns putting off the expected pattern one time step

In the standard case, given that a perturbation is to occur for a given pattern presentation, the perturbation type is selected randomly among the above 3 options with equal likelihood. 

During the test phase, for each pattern presented to the network, we recorded the KNN Classifier's classification of the Union SDR. The ground truth is taken to be the label of the current sequence being presented to network. This implies that for perturbations 1-3, the correct classification should still be that of the current sequence. To summarize, the average rate of correct classifications during the test phase is computed.

### Code and Parameters

There are two parameter sets: one with Union SDR size at 20% and another at 2%. There were a range of perturbation rates from 0-90% for these two sets. Given that a perturbation will occur for a given pattern presentation, the chance of a sequence jump was fixed 5% for all conditions.

The full parameter set can be found [here](https://github.com/numenta/nupic.research/tree/master/union_pooling/union_pooling/experiments/variation_robustness/params).

Python script implementation of experiment is [here](https://github.com/numenta/nupic.research/tree/master/union_pooling/union_pooling/experiments/variation_robustness).

### Results

#### Comparing Perturbation Types (2048 columns) 

Here we plot the classification accuracy as a function of increasing perturbation rate. The red and purple conditions are the "baselines" for equally likely perturbations of the 3 types. The 20% condition boasts better performance. The other three conditions explore having only one type of perturbation at a time with a 20% Union SDR limit. 

![Comparing Perturbation Types](http://i.imgur.com/KD9kLuh.png)
Direct link to plot image [here](http://i.imgur.com/KD9kLuh.png)

#### Fixed Substitution Variation (2048 columns) 

In this variation we more strictly controlled for the number of perturbations that occurred. Rather than adding perturbations randomly, we tested an exact number of substitution-only perturbations at random locations in the sequence. The conditions for number of perturbations ranged from 0 to the length of the sequences tested (13). The classification scoring method was the same as in the original test. We found similar classification performance to the original test.

![Fixed Number of Substitutions](http://i.imgur.com/eaGRB9a.png)
Direct link to plot image [here](http://i.imgur.com/eaGRB9a.png)



