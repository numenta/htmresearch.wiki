# Union Pooler Algorithm Pseudocode

### Data Structures
`activeInput` ­- Binary vector representing active cells from Temporal Memory 

`predictedActiveInput` - Binary vector representing correctly predicted active cells from Temporal Memory 

`poolingActivation` - A vector of scalar activation values for each cell in the Union Pooler

### Parameters
`activeOverlapWeight` - ­Weight given to overlap due to activeInput

`predictedActiveOverlapWeight` ­- Weight given to overlap due to predictedActiveInput 

`activationFunction` -­ A function that updates a pooling activation value based on an excitation or a decay. Possible forms include linear, exponential, or logistic.

`maxUnionActivity` -­ Maximum allowed size of the union SDR as a percentage of the number of Union Pooler cells 

### Algorithm



