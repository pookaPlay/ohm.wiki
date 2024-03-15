![image](https://github.com/pookaPlay/ohm/assets/17442142/5acbab1e-a0fb-43c2-b87d-f2ecfd3cea3a)

The figure shows another way to think about and/or implement a network of OHM nodes. In this figure we
put all the local FILO memory stacks in one place and compute the OHM Node outputs in two passes:

1. LSB pass: You can think of the LSB computation as feature extraction, or input embedding. It can increase the number of bits used in the representation. For example, adding two K-bit numbers produces a (K+1)-bit sum. The figure also highlights that there are two different types of data involved in the LSB computation: input data and weights. Our initial work will treat these differently (as is done in machine learning) but this distinction may not be necessary. Note, we use the term weights but the parameters we are currently focused on might be better described as bias terms, or offsets. 

2. MSB pass: This implements the non-linear part of the OHM node (similar to the ReLU in other neural networks). It implements a Stack Filter which selects one of the inputs as the output. For K-bit inputs, the Stack Filter can sometimes identify which input in fewer than K-bits and stop early. We use this to reduce the number of bits in the output representation. For example, if the input selected by the filter was [1 0 1 1 0 1 1 0] and this was determined after only 5 bits, the output would be [1 0 1 1 0] and we throw away the 3 LSBs - the selection filter did not need them for that particular set of inputs. 

![image](https://github.com/pookaPlay/ohm/assets/17442142/4db432f4-e06a-46da-85b9-ba7324a70b92)

The figure above shows the same thing but highlights a few more details. 