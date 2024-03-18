![image](https://github.com/pookaPlay/ohm/assets/17442142/0c9bfb75-1608-4c2b-990a-f4c86b23e725)

In this figure we imagine a fully connected set of OHM nodes, where the number of nodes is equal to the input dimension. In the figure, the fully connected layer is operating on the same input embedding, but this does not have to be the case. Another choice is to have a different set of biases $[b_0, b_1, .., b_N]$ associated with each OHM node. 

The choice depends (in part) on how many parameters we want to use for the OHM node. For example, in the figure we imagine the simplest case where there is one integer parameter for the OHM node which corresponds to the threshold of an Order Statistic. Enumerating this node parameter with the position in the array results in the complete sort shown. That is, the top node $w_0=0$ implements a maximum and the bottom node $w_{N-1}=N-1$ implements a minimum. The sorting network example is implemented in test_RUN_SORT_NETWORK.py 

[A picture of the Order Statistic PBF](https://github.com/pookaPlay/ohm/wiki/Node-%E2%80%90-Part-3) 


Another parameterization

![image](https://github.com/pookaPlay/ohm/assets/17442142/44318fb6-a852-4b40-9336-e93618087c94)
