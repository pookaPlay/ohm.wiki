![image](https://github.com/pookaPlay/ohm/assets/17442142/0c9bfb75-1608-4c2b-990a-f4c86b23e725)

In this figure we imagine a fully connected set of OHM nodes, where the number of nodes is equal to the input dimension. In the figure, the fully connected layer is operating on the same input embedding, but this does not have to be the case. Another choice is to have a different set of biases $[b_0, b_1, .., b_N]$ associated with each OHM node. 

The choice depends (in part) on how many parameters we want to use for the OHM node. For example, in the figure we imagine the simplest case where there is one integer parameter for the OHM node which corresponds to the threshold of an Order Statistic. Enumerating this node parameter with the position in the array results in the complete sort shown. That is, the top node $w_0=0$ implements a maximum and the bottom node $w_{N-1}=N-1$ implements a minimum. The sorting network example is implemented in test_RUN_SORT_NETWORK.py 

Here we look more closely at the Positive Boolean Function (PBF). 
The figure below shows bit-serial computation nodes for linearly separable PBFs. 

![image](https://github.com/pookaPlay/ohm/assets/17442142/d5b70154-6d33-4a1f-a4be-2745e00b109f)

On the left is the case used for the figure in [DataFlow](https://github.com/pookaPlay/ohm/wiki/Dataflow-%E2%80%90-Part-2). Each node has a single parameter $thresh$ that controls which order statistic is selected (from the maximum to the minimum). The computation is efficiently implemented with a binary adder tree that has $log(D)$ internal state and updates in 1 clock cycle. 

On the right is a more general class of PBFs defined by introducing $D$ additional parameters (or weights). In the figure we set the original threshold to zero (we ignore it for now). Note in the picture, the 'X' multiplication symbol is in fact a binary AND with no internal state, while the $+$ addition symbol represents a bit-serial adder with $1$-bit internal state. One of the reasons it's confusing is because the picture doesn't capture the fact that the weight parameters could be represented with more than a single bit. 

Before going there, it is worth noting another special case for the weighted sum on the right. Instead of using a single parameter to specify a threshold (as we did on the left) we could use it to select which weight should be non-zero. This corresponds to a multiplexer, and if we vary that free parameter from 0 at the top to $N-1$ at the bottom then it would look something like the figure below. 

![image](https://github.com/pookaPlay/ohm/assets/17442142/44318fb6-a852-4b40-9336-e93618087c94)
