This is a sandbox for playing with machine learning ideas in space, time and precision. This is a list of directions (past, present and future) that still seem interesting. 

## Playing with Precision

The number of bits in the binary encoding fixes the maximal extents of the data. In experiments we typically start with real-valued data where each dimension has the same extents -3.0 -> 3.0 and we map this to K bits:

$$-2^{k-1}-1 ... 2^{k-1}-1$$ 

In practice, predicting "extents" (the dynamic range) of data can be problematic, and in many cases, the crux of the problem. Data is full of low-probability outliers and 3 sigma is usually not enough. Getting these extents right beforehand is particularly important for Analog-to-Digital Conversion at the sensor. In this case, the extents could be set much higher at the cost of underutilizing the MSBs. At the other extreme, reducing the extents too much, means increasing the amount of data that gets clipped. 

| Function | Weights   | Ticks Above | Ticks Below |
| -------- | --------  | ----------- | ----------- |
| MAX      | W=1, T=1  | 1           | 1+log(D)      |
| MED      | W=1, T=D/2| D/2         | 1+log(D)      |
| MUX      | W=D, T=D  | 0           | log(D)+log(D) |

* The "Bit-Serial Binary-Encoded Stack Filter" is most efficient for D >> K (compared to Stack Index Filter)

## Unsupervised Adaptation rules

Online parameter updates find local minima, or semi-stable regions, of parameter space. 

### PTF Threshold Update

The simplest possible update might be to lower the threshold when the PTF output is 0 and increase the threshold when the PTF output is 1. This rule will find the threshold value for which the expected output of the PTF over a particular dataset is approximately 50%. This might actually be reasonable if the dataset is uniformly distributed across it's full extent. This is because the Stack Filter output is one of the inputs, and each bit represents 50% of the input space. 

We note that these statistics are not changed by the two cases mentioned previously: 
1. Sign extending data to underutilized MSBs introduces equal numbers of 1's and 0's. 
2. Clipping leads to an equal increase in the number of samples that are "all 1" or "all 0" (the max and min extents). 

### PTF Weight Update

Depending on the data the threshold will go on random walks of various lengths, and eventually run into the threshold's extent. The family of Stack Filters defines extents for the threshold at a minimum of T=0 and a maximum of T=TMax=Sum(weights)-1. Outside of this range the Stack Filter output will not necessarily be one of the inputs. We enhance the update rule to keep the threshold within this range:
* When the threshold is 0, and the update is to decrease, increase the weight associated with the MAX input. 
* When the threshold is TMax-1, and the update is to increase, increase the weight associated with the MIN input. 

Note that the maximum threshold depends on the total weight so increasing any weight increases the thresholds extent or dynamic-range. In the update rule, the MAX and MIN samples are the Stack Filter output when the threshold value is at the extents. 

## Associative Memory 

* Simple (one pass) memorization rules for learning Bias parameters. 

## PTF Learning
* Lots of prior work


