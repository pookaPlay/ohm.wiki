![image](https://github.com/pookaPlay/ohm/assets/17442142/0c9bfb75-1608-4c2b-990a-f4c86b23e725)

The figure above shows the same thing as [before](https://github.com/pookaPlay/ohm/wiki/Dataflow-%E2%80%90-Part-1) but highlights a few more details. In this case we imagine a fully connected set of OHM nodes, where the number of nodes is equal to the input dimension. In the figure, the fully connected layer is operating on the same input embedding, but this does not have to be the case. Another choice is to have a different set of biases $[b_0, b_1, .., b_N]$ associated with each OHM node. 

The choice depends (in part) on how many parameters we want to use for the OHM node. For example, in the figure we imagine the simplest case where there is one integer parameter for the OHM node which corresponds to the threshold of an Order Statistic. Enumerating this node parameter with the position in the array results in the complete sort shown. That is, the top node $w_0=0$ implements a maximum and the bottom node $w_{N-1}=N-1$ implements a minimum. 

![image](https://github.com/pookaPlay/ohm/assets/17442142/14df78b5-eb85-4398-b88e-d82aa620c497)
