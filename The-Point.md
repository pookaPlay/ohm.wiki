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

* PTF Threshold Update: The simplest possible update might be to lower the threshold when the PTF output is 0 and increase the threshold when the PTF output is 1. This rule will find the threshold value for which the expected output of the PTF over a particular dataset is approximately 50%. 

Note, that the PTF is sub-threshold so the PTF output statistics depend not only on the data but also on the precision of the binary coded representation. If the data were uniformly distributed across the input space and made full use of the representations dynamic range, we might expect the PTF output rate to be 50% because the output from the Stack Filter is one of the inputs. 
By choosing a binary encoding we fix the maximal extents of the data in the number of bits. 
In experiments we typically start with real-valued data in the range -1.0 -> 1.0 and map this to K bits:

$$-(2^{k-1}-1) -> 2^{k-1}-1$$ 


* Bias Weight Updates: 

## Associative Memory 

* Simple (one pass) memorization rules for learning Bias parameters. 

## PTF Learning
* Lots of prior work


