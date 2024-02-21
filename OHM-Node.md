The Bit-Serial implementation of OHM Neural Networks reduces to a very simple data-flow architecture where data bit-streams alternate between least-significant-bit (LSB) and most-significant-bit (MSB) computation. The figure shows the main components in the OHM Node. 

![image](https://github.com/pookaPlay/ohm/assets/17442142/7cad4c89-2d43-4846-9fdc-0f51db7d0433)

The LSB computation adds a k-bit weight to a k-bit input, and produces a (k+1) bit output, increasing the bit-width of the representation. Not shown in the figure is the fact that each input is in fact duplicated as it enters the OHM node. The integer value of this duplicate input is then multiplied by -1 and provided to a second addition circuit. In summary, for D inputs there are 2*D additions with 2*D individual weights. The (k+1)-bit outputs from the 2*D additions are "reversed" to provide the 2*D inputs of the Stack Filter in MSB-first order. If you are confused like I am there is another figure below.  

The MSB computation implements a Stack Filter with 2*D inputs and produces one of these inputs as an output. Depending on the data, the MSB computation can sometimes identify which is the correct input in fewer than k+1 bits and stop early. 

The lsb2msb and msb2lsb components handle the "reversing" and are implemented with 2 time multiplexed First-In-Last-Out (FILO) stacks shown in the figure below.  

![image](https://github.com/pookaPlay/ohm/assets/17442142/2016fbcb-d800-401c-a1ff-2a6736917eab)


![image](https://github.com/pookaPlay/ohm/assets/17442142/f33c45cf-50e4-4dc4-8992-fae92ad45bdc)

