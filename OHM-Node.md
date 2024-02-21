The Bit-Serial implementation of OHM Neural Networks reduces to a very simple data-flow architecture where data bit-streams alternate between least-significant-bit (LSB) and most-significant-bit (MSB) computation. The figure shows the main components. 

![ohm_node](https://github.com/pookaPlay/ohm/assets/17442142/e5198a2d-6518-4998-ab61-37748f0d2923)

![image](https://github.com/pookaPlay/ohm/assets/17442142/7cad4c89-2d43-4846-9fdc-0f51db7d0433)

The LSB computation adds a k-bit weight to a k-bit input, and produces a (k+1) bit output, increasing the bit-width of the representation. It can be thought of as feature extraction (or embedding).  The MSB computation is analogous to the traditional "nonlinearity" in neural networks (e.g. the ReLU) but for OHM it is a Stack Filter. The Stack Filter has multiple inputs and selects one of these inputs as an output. Depending on the data, the MSB computation can sometimes identify the unique input in fewer than k+1 bits and stop early. 

The lsb2msb and msb2lsb components are implemented with 2 time multiplexed First-In-Last-Out (FILO) stacks shown in the figure below.  

![image](https://github.com/pookaPlay/ohm/assets/17442142/2016fbcb-d800-401c-a1ff-2a6736917eab)


