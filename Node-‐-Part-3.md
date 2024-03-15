Here we look more closely at the Positive Boolean Function (PBF) in [Node Part 2](https://github.com/pookaPlay/ohm/wiki/Node-%E2%80%90-Part-2). 
The figure below shows bit-serial computation nodes for the linearly separable PBFs. 

![image](https://github.com/pookaPlay/ohm/assets/17442142/14df78b5-eb85-4398-b88e-d82aa620c497)

On the left is the case used for the figure in [DataFlow](https://github.com/pookaPlay/ohm/wiki/Dataflow-%E2%80%90-Part-2). Each node has a single parameter $thresh$ that controls which order statistic is selected (from the maximum to the minimum). The computation is efficiently implemented with a binary adder tree that has $log(D)$ internal state and updates in 1 clock cycle. 

On the right is a more general class of PBFs defined by introducing $D$ additional parameters (or weights). In the figure we set the original threshold to zero - largely to ignore it, but the topic will come up again later!


