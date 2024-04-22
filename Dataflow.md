![image](https://github.com/pookaPlay/ohm/assets/17442142/5acbab1e-a0fb-43c2-b87d-f2ecfd3cea3a)

The figure shows one way to think about and/or implement a network of OHM nodes. In this figure we
put all the local FILO memory stacks in one place and compute the OHM Node outputs in two passes:

1. LSB pass: You can think of the LSB computation as feature extraction, or input embedding. It can increase the number of bits used in the representation. For example, adding two K-bit numbers produces a (K+1)-bit sum. The figure also highlights that there are two different types of data involved in the LSB computation: input data and weights. Our initial work treats these differently (as is done in machine learning) but this distinction may not be necessary. Note, we use the term weights but the parameters we are currently focused on might be better described as bias terms, or offsets. 

2. MSB pass: This implements the non-linear part of the OHM node (similar to the ReLU in other neural networks). It implements a Stack Filter which selects one of the inputs as the output. For K-bit inputs, the Stack Filter can sometimes identify which input in fewer than K-bits and stop early. This could also be used to reduce the number of bits in the output representation. For example, if the input selected by the filter was [1 0 1 1 0 1 1 0] and this was determined after only 5 bits, the output would be [1 0 1 1 0] and we throw away the 3 LSBs - the selection filter did not need them for that particular set of inputs. 

![image](https://github.com/pookaPlay/ohm/assets/17442142/43d19ca3-91da-4b6b-9570-b2a49e6220a1)

In this figure we imagine a fully connected set of OHM nodes, where the number of nodes is equal to the input dimension. In the figure, the fully connected layer is operating on the same input embedding. 

Another decision to be made is the number (and type) of parameters for the Stack Filter. The figure below shows some linearly separable Stack Filter function classes. On the left is a simple case where we sum up all the inputs and then threshold the sum. The one integer parameter corresponds to the threshold of an Order Statistic. In the top figure, we enumerate this parameter by the position of the Stack Filter in the array. This produces a sorting network. That is, the top node $w_0=0$ implements a maximum and the bottom node $w_{N-1}=N-1$ implements a minimum. The sorting network example is implemented in test_RUN_SORT_NETWORK.py 

![image](https://github.com/pookaPlay/ohm/assets/17442142/d5b70154-6d33-4a1f-a4be-2745e00b109f)

On the right in the figure above is a more general class of PBFs defined by introducing $D$ parameters (or weights). In the figure we set the original threshold to zero (we ignore it for now). Note, that instead of using a single parameter to specify a threshold (as we did on the left) we could use it to select which weight should be non-zero. This corresponds to a multiplexer, and if we vary that free parameter from 0 at the top to $N-1$ at the bottom then it would look something like the figure below. In this case it doesn't really matter if the computation happens in MSB or LSB order. 

![image](https://github.com/pookaPlay/ohm/assets/17442142/abb25025-8e77-41ab-a6ed-3578162817cb)
