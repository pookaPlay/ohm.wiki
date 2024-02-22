![image](https://github.com/pookaPlay/ohm/assets/17442142/d5047e21-9856-4404-bca9-0ffa131786ab)

The figure shows another way to think about and/or implement a network of OHM nodes. In this figure we
put all the local FILO memory stacks in one place and compute the OHM Node outputs in two passes:

1. LSB pass: You can think of the LSB computation as feature extraction, or input embedding. It can increase the number of bits used in the representation. For example, adding two K-bit numbers produces a (K+1)-bit sum. The figure also highlights that there are two different types of data involved in the LSB computation: input data and weights. Our initial work will treat these differently (as is done in machine learning) but this distinction may not be necessary. Note, we use the term weights but the parameters we are currently focused on might be better described as bias terms, or offsets. 

2. MSB pass: This implements the non-linear part of the OHM node (plays an analogous role to the ReLU). It acts a "selection" filter since it selects one of the inputs as the output. For K-bit inputs, the MSB computation can sometimes identify which input should be the output in fewer than K-bits and stop early. 
