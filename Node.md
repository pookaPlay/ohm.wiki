## OHM Node
The Bit-Serial implementation of OHM Neural Networks reduces to a very simple data-flow architecture where data bit-streams alternate between least-significant-bit (LSB) and most-significant-bit (MSB) computation. The figure shows the main components in the OHM Node. 

[[images/Node1.png]]

The inputs to the OHM node are LSB-first two's complement bitstreams. The LSB computation adds a k-bit weight to a k-bit input, and produces a (k+1) bit output, increasing the bit-width of the representation. Not shown in the figure is the fact that each input is in fact duplicated as it enters the OHM node. This duplicate input is multiplied by -1 before entering a second addition circuit. In summary, for D inputs there are 2*D additions with 2*D individual weights. The (k+1)-bit outputs from the 2*D additions are "reversed" to provide the 2*D inputs of the Stack Filter in MSB-first order. Another figure might help:

[[images/Node2.png]]  

The MSB computation implements a Stack Filter with 2*D inputs and produces one of these inputs as an output. Depending on the data, the MSB computation can sometimes identify which is the correct input in fewer than k+1 bits and stop early. 

Code for this example is in test_OHM_WOS.py

## PTF

The figure below shows bit-serial Stack Filters for two different linearly separable Positive Boolean Function (PBF) classes. 

[[images/NodePTF.png]]

On the left, each node has a single parameter $thresh$ that controls which order statistic is selected (from the maximum to the minimum). 

On the right is a more general class of PBFs defined by introducing $D$ additional parameters (or weights). In the figure we set the original threshold to zero (we ignore it for now). 

The picture needs to be fixed: the 'X' multiplication symbol is, in fact, a binary AND (with no internal state) while the $+$ addition symbol represents a bit-serial adder with $1$-bit internal state! The fundamental problem with figure is that it doesn't show what happens with time... 

