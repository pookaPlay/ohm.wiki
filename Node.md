## Part 1
The Bit-Serial implementation of OHM Neural Networks reduces to a very simple data-flow architecture where data bit-streams alternate between least-significant-bit (LSB) and most-significant-bit (MSB) computation. The figure shows the main components in the OHM Node. 

![image](https://github.com/pookaPlay/ohm/assets/17442142/7cad4c89-2d43-4846-9fdc-0f51db7d0433)

The inputs to the OHM node are LSB-first two's complement bitstreams. The LSB computation adds a k-bit weight to a k-bit input, and produces a (k+1) bit output, increasing the bit-width of the representation. Not shown in the figure is the fact that each input is in fact duplicated as it enters the OHM node. This duplicate input is multiplied by -1 before entering a second addition circuit. In summary, for D inputs there are 2*D additions with 2*D individual weights. The (k+1)-bit outputs from the 2*D additions are "reversed" to provide the 2*D inputs of the Stack Filter in MSB-first order. Another figure might help:
  
![image](https://github.com/pookaPlay/ohm/assets/17442142/41d7cef8-e91f-4087-8564-3e43ca226897)

The MSB computation implements a Stack Filter with 2*D inputs and produces one of these inputs as an output. Depending on the data, the MSB computation can sometimes identify which is the correct input in fewer than k+1 bits and stop early. The lsb2msb and msb2lsb components handle the "reversing" and are implemented with 2 time multiplexed First-In-Last-Out (FILO) stacks shown in the figure below.  

![image](https://github.com/pookaPlay/ohm/assets/17442142/2016fbcb-d800-401c-a1ff-2a6736917eab)

Code for this example is in test_OHM_WOS.py

## Part 2

Given how similar the dataflow architecture is for both LSB and MSB computations, we compare what the computational blocks look like. 

![image](https://github.com/pookaPlay/ohm/assets/17442142/be9add03-aa7d-4de8-ad51-7ba4cb821661)

For 2 inputs both circuits can be described by the functional diagram in the top-left. Z is a 1-bit local state and f and g are Boolean functions. For the LSB adder, Z is the carry-bit. For the MSB computation, Z is the "sticky latch" and f is any Positive Boolean Function. 

On the right in the figure is what happens when you add more inputs to the MSB computation: the local state is associated with a particular input and each new input adds an additional bit (O(D)). This is different to how the LSB computation scales with fan-in which requires O(logD) additional bits for the adder tree. 

## Part 3

The figure below shows bit-serial Stack Filters for two different linearly separable Positive Boolean Function (PBF) classes. 

![image](https://github.com/pookaPlay/ohm/assets/17442142/d5b70154-6d33-4a1f-a4be-2745e00b109f)

On the left is the case used for a [sorting network example.](https://github.com/pookaPlay/ohm/wiki/Dataflow-%E2%80%90-Part-2) Each node has a single parameter $thresh$ that controls which order statistic is selected (from the maximum to the minimum). The computation is implemented with a binary adder tree that has $log(D)$ internal state and updates in 1 clock cycle. 

On the right is a more general class of PBFs defined by introducing $D$ additional parameters (or weights). In the figure we set the original threshold to zero (we ignore it for now). Note in the picture, the 'X' multiplication symbol is in fact a binary AND with no internal state, while the $+$ addition symbol represents a bit-serial adder with $1$-bit internal state. One of the reasons it's confusing is because the picture doesn't capture the fact that the weight parameters could be represented with more than a single bit.

