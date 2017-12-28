# Bitcoin Price Series
In the Markov setting of reinforcement learning, it is assumed that the current state of the agent is sufficient to determine the next optimal action of the agent. <br>
In this reinforcement learning setup, the state of the agent is *partially observable*, that is, there is no explicitly defined state of the agent contrary to the example of chess, where the current state of the board is sufficient to determine the next optimal move for a agent.<br>
As a result of which, the state of the agent is to be inferred from what the agent has observed so far or from historical information.<br>
In this regard, the historical prices series of Bitcoin is taken as input to determine the current state of the network and **Deep Sense** is used to generate the state representation of the time series.

## Input
A time horizon is fixed (depends upon the frequency and the number of entries in the time series) which is the number of entries of historical prices taken from the current timestamp to generate the representation of the state. That is, at any timestamp, the number of previous Bitcoin prices taken to infer the state of the agent is fixed and this time series is input to *Deep Sense* to generate the state representation.<br>
Along with the historical prices, as inspired from this [Medium post](https://hackernoon.com/the-self-learning-quant-d3329fcc9915), common technical indicators like *Simple Moving Average* (15 to 60 periods), *Relative Strength Index* and *Average True Range* are also input to *Deep Sense*.<br>
[TA-Lib](https://mrjbq7.github.io/ta-lib/) is used for generating these technical indicators. 

## Deep Sense
*Deep Sense* architecture partitions the input time series based upon their timestamps.
- processes each partition using a multi-layered convolutional network to generate a high level representation of each partition which contains all the intra partition dependencies
- uses a *Recurrent Neural Network* (Stacked **GRU** in this case) to combine the high level representations of each partition obtained from the convolutional network into a single vector (*the final internal state of the Recurrent Network*)
The final internal state of the Recurrent Network is used as the representation of the current state of the agent.

## Implementation
### Convolutional Network
![model](https://github.com/samre12/deep-trading-agent/blob/master/assets/schema/ConvolutionThroughTime.png)
### Stacked GRU 
![model](https://github.com/samre12/deep-trading-agent/blob/master/assets/schema/GRUThroughTime.png)
### Q Function Estimator
![model](https://github.com/samre12/deep-trading-agent/blob/master/assets/schema/StateRepresentation.png)