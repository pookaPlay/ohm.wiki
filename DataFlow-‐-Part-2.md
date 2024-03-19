![image](https://github.com/pookaPlay/ohm/assets/17442142/0c9bfb75-1608-4c2b-990a-f4c86b23e725)

In this figure we imagine a fully connected set of OHM nodes, where the number of nodes is equal to the input dimension. In the figure, the fully connected layer is operating on the same input embedding, but this does not have to be the case. We usually associate a different set of biases $[b_0, b_1, .., b_N]$ with each OHM node. 

Another choice is how many parameters we want to use for the Stack Filter part of the OHM node. The figure below shows some linearly separable stack Filter circuits. On the left is a simple case where we sum up all the inputs and then threshold the sum. The one integer parameter corresponds to the threshold of an Order Statistic. In the top figure, we enumerate this parameter by the position of the Stack Filter in the array. This produces a sorting network. That is, the top node $w_0=0$ implements a maximum and the bottom node $w_{N-1}=N-1$ implements a minimum. The sorting network example is implemented in test_RUN_SORT_NETWORK.py 

![image](https://github.com/pookaPlay/ohm/assets/17442142/d5b70154-6d33-4a1f-a4be-2745e00b109f)

On the right in the figure above is a more general class of PBFs defined by introducing $D$ parameters (or weights). In the figure we set the original threshold to zero (we ignore it for now). Note, that instead of using a single parameter to specify a threshold (as we did on the left) we could use it to select which weight should be non-zero. This corresponds to a multiplexer, and if we vary that free parameter from 0 at the top to $N-1$ at the bottom then it would look something like the figure below. In this case it doesn't really matter if the computation happens in MSB or LSB order. 

![image](https://github.com/pookaPlay/ohm/assets/17442142/014acbab-750e-4691-8437-fbd8ad230866)

