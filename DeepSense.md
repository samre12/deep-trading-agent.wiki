# Deep Sense
*Deep Sense* architecture partitions the input time series based upon their timestamps.
- processes each partition using a multi-layered convolutional network to generate a high level representation of each partition which contains all the intra partition dependencies
- uses a *Recurrent Neural Network* (Stacked **GRU** in this case) to combine the high level representations of each partition obtained from the convolutional network into a single vector (*the final internal state of the Recurrent Network*)
The final internal state of the Recurrent Network is used as the representation of the current state of the agent.

# Implementation
## Convolutional Network
![model](https://github.com/samre12/deep-trading-agent/blob/master/assets/schema/ConvolutionThroughTime.png)
## Stacked GRU 
![model](https://github.com/samre12/deep-trading-agent/blob/master/assets/schema/GRUThroughTime.png)
## Q Function Estimator
![model](https://github.com/samre12/deep-trading-agent/blob/master/assets/schema/StateRepresentation.png)