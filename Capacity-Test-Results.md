# *10/8/14*

- External context-free sensory signal + motor signal in L4
- Unlimited segments per cell in L4

## Test A

### Parameters

    nSensor: 512
    wSensor: 20
    nMotor: 512
    wMotor: 20
    (TM) maxSegmentsPerCell: infinite
    (TP) potentialPct: 0.9
    (TP) initConnectedPct: 0.5

### Results

[results_10-8-14_a.xlsx](files/capacity_test/results_10-8-14_a.xlsx)

## Test B

### Parameters

    nSensor: 1024
    wSensor: 20
    nMotor: 1024
    wMotor: 20
    (TM) maxSegmentsPerCell: infinite
    (TP) potentialPct: 0.9
    (TP) initConnectedPct: 0.5

### Results

[results_10-8-14_b.xlsx](files/capacity_test/results_10-8-14_b.xlsx)

# *12/9/14*

- [Lateral connections in L4](https://github.com/numenta/nupic.research/wiki/Modification-to-sensory-motor-temporal-memory-(Layer-4)-algorithm)
- Limited number of segments per cell in L4

Note: Some of the `distinctness confusion` readings seem messed up: see [this issue](https://github.com/numenta/nupic.research/issues/89).

## Test A

### Parameters

    nSensor: 512
    wSensor: 20
    nMotor: 512
    wMotor: 20
    (TM) maxSegmentsPerCell: 254
    (TP) potentialPct: 0.9
    (TP) initConnectedPct: 0.5

### Results

[results_12-9-14_a.xlsx](files/capacity_test/results_12-9-14_a.xlsx)

## Test B

### Parameters

    nSensor: 1024
    wSensor: 20
    nMotor: 1024
    wMotor: 20
    (TM) maxSegmentsPerCell: 254
    (TP) potentialPct: 0.9
    (TP) initConnectedPct: 0.5

### Results

[results_12-9-14_b.xlsx](files/capacity_test/results_12-9-14_b.xlsx)