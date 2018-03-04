# Reward Function
Let,
- *l(t<sub>i</sub>)* be the amount of long currency, 
- *s(t<sub>i</sub>)* be the amount of short currency and 
- *p(t<sub>i</sub>)* be the price of the currency
at time instant *t<sub>i</sub>*.
## unrealized PnL
At any timestamp, the reward given to the agent is the actual value its portfolio. It is defined by,<br>
![equation](http://mathurl.com/y9qbusye.png)
- non zero intermediate rewards allow the agent to converge to a trading strategy in less number of iterations
- however, frequent intermediate rewards are often noisy and tend to destabilize the trading process

## exponentially weighted unrealized PnL
![equation](http://mathurl.com/y7ja2u5e.png)<br>
where *r<sub>i</sub>* is the *unrealized PnL reward* at *r<sub>i</sub>* time instant, *&#969;* is suitable parameter and *k* is the number of lag terms in the exponential weighted average
- balances out the two extremes as described above
- serves dual objectives in guiding policy learning,
    1. it provides the agent intermediate rewards to facilitate fast learning of the trading strategy
    2. weighted average over past rewards tends to reduce the noise in the rather frequent rewards



