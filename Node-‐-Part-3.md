The figure below shows bit-serial Stack Filters for two different linearly separable Positive Boolean Function (PBF) classes. 

![image](https://github.com/pookaPlay/ohm/assets/17442142/d5b70154-6d33-4a1f-a4be-2745e00b109f)

On the left is the case used for a [sorting network example.](https://github.com/pookaPlay/ohm/wiki/Dataflow-%E2%80%90-Part-2) Each node has a single parameter $thresh$ that controls which order statistic is selected (from the maximum to the minimum). The computation is implemented with a binary adder tree that has $log(D)$ internal state and updates in 1 clock cycle. 

On the right is a more general class of PBFs defined by introducing $D$ additional parameters (or weights). In the figure we set the original threshold to zero (we ignore it for now). Note in the picture, the 'X' multiplication symbol is in fact a binary AND with no internal state, while the $+$ addition symbol represents a bit-serial adder with $1$-bit internal state. One of the reasons it's confusing is because the picture doesn't capture the fact that the weight parameters could be represented with more than a single bit.