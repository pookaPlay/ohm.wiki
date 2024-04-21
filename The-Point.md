This is a sandbox for playing with machine learning ideas in space, time and precision. This is a list of directions (past, present and future) that still seem interesting. 

## Playing with precision

* The "Bit-Serial Binary-Encoded Stack Filter" is most efficient for D >> K (compared to Stack Index Filter)

| Function | Weights   | Ticks Above | Ticks Below |
| -------- | --------  | ----------- | ----------- |
| MAX      | W=1, T=1  | 1           | 1+log(D)      |
| MED      | W=1, T=D/2| D/2         | 1+log(D)      |
| MUX      | W=D, T=D  | 0           | log(D)+log(D) |

## Unsupervised Adaptation rules

Online parameter updates find local minima, or semi-stable regions, of parameter space. 

### PTF Threshold Update

The simplest possible update might be to lower the threshold when the PTF output is 0 and increase the threshold when the PTF output is 1. This rule will find the threshold value for which the expected output of the PTF over a particular dataset is approximately 50%. 

The PTF is sub-threshold so the PTF output statistics depend not only on the data but also on the efficiency of the binary coded representation. 
The number of bits in the binary encoding fixes the maximal extents of the data. In experiments we typically start with real-valued data where each dimension has the same extents -3.0 -> 3.0 and we map this to K bits:

$$-2^{k-1}-1 ... 2^{k-1}-1$$ 

If the data really was uniformly distributed across this representation, we might expect the PTF output rate to be 50% because the Stack Filter output is one of the inputs and each bit represents 50% of the input space. 

In practice, presetting "extents" of data can be problematic, and in many cases, the crux of the problem. Data is full of low-probability outliers and 3 sigma is usually not enough. Getting these extents right beforehand is particularly important for Analog-to-Digital Conversion at the sensor. In this case, the extents could be set much higher, underutilizing the MSBs and the expected PTF output would be <50%. At the other extreme, we set the extents too low, we clip the data, and the expected output would be >50%. 

* Decreasing the threshold (underutilizing MSBs case) moves the Stack Filter output closer to the Maximum. 
* Increasing the threshold (overutilized case) moves output closer to the Minimum.

### PTF Weight Update

Depending on the data and the efficiency of the representation, the threshold will go on random walks of various lengths, and eventually run into the threshold's extent. The family of Stack Filters defines extents for the threshold at a minimum of T=1 (assuming >= threshold) and a maximum of Tmax=Sum(weights). Outside of this range the Stack Filter output will not necessarily be one of the inputs. To keep the threshold within this range we must enhance our update rule:
* When the threshold is 1, and the update is to decrease, increase the weight associated with the MIN input. 
* When the threshold is TMax, and the update is to increase, increase the weight associated with the MAX input. 

The simplest possible up

## Associative Memory 

* Simple (one pass) memorization rules for learning Bias parameters. 

## PTF Learning
* Lots of prior work


