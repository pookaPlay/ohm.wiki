The number of bits in the binary encoding fixes the maximal extents of the data. In experiments we typically start with real-valued data where each dimension has the same extents -3.0 -> 3.0 and we map this to K bits:

$$-2^{k-1}-1 ... 2^{k-1}-1$$ 

In practice, predicting "extents" (the dynamic range) of data can be hard, and in many cases, the crux of the problem. Data is filled with low-probability outliers and 3 sigma is not enough! Getting these extents right beforehand is particularly important for Analog-to-Digital Conversion at the sensor. In this case, the extents could be set much higher at the cost of underutilizing the MSBs. At the other extreme, reducing the extents too much, means increasing the amount of data that gets clipped. 

The bit-serial Stack Filter of D inputs is applied to binary encoded integers that are K-bits long. For each tick (of the clock) we run the PTF, starting with the MSB. The PTF itself is a linearly separable binary function that could (should) be computed in 1 clock step [*], but this does get harder to do as D increases. The PTF is a weighted sum with binary inputs which can be implemented with a bit-serial conditional adder tree. 

![image](https://github.com/pookaPlay/ohm/assets/17442142/5eb88372-cefc-4239-9e3e-087b7fc55efb)

In the figure, the input (and blue circuit) run MSB first, and for each bit, we run a LSB inner loop. We can then count how many clock ticks for different parameter settings to get a better idea of when the Stack Filter will stop early.  

| Function | Weights   | Threshold | MSB Ticks | LSB Ticks |
| -------- | --------  | --------- | --------- | --------- |
| MAX      | W=1       | T=1      | 1..D        | log(D)+1    |
| MED      | W=1       | T=D/2    | D           | log(D)+1    |
| MIN      | W=1       | T=D      | 1..D        | log(D)+1    |
| MUX      | W=D       | T=D      | 0           | log(D)+log(D) |

The MUX can be identified in the more general weight setting pretty easily. This could be used for lossless structural pruning of the network. We could also generalize the notion of the MUX to a BI-MUX, TRI-MUX, in which case we look for subsets of inputs for which the minimum weight is larger than the maximum weight of the remaining inputs. With the right threshold, this means the Stack Filter output is guaranteed to be one from the subsets. To analyze this further it might be worth thinking about an edge (graph) representation for the Positive Threshold Function - connected components in weight space. 

[*] opportunity for the analog/memristor/unconventional "sub-threshold" device here
