# Successive Approximation Analog-to-Digital Conversion.

The main component in the OHM node, is a bit-serial circuit for [Stack Filters](https://github.com/pookaPlay/ohm/wiki/Stack-Filters-and-Weighted-Order-Statistics) introduced by Chen [1]. They describe their circuit as an extension, or generalization, of Successive Approximation analog-to-digital conversion. We try to summarize their narrative here because it's so cool, but check out the paper. 

![image](https://github.com/pookaPlay/ohm/assets/17442142/f724bc27-cc0a-4223-be71-662077bc14e3)

The basic idea behind the A/D converter (left in the Figure) is to perform a binary search to match the analog input value to an incrementally constructed representation as a binary string. This process is controlled by the successive approximation register and proceeds most significant bit (MSB) first. The analog input signals must be sampled-and-held for the K clock cycles required to produce a K-bit binary encoding. In the middle of the figure is a hybrid analog/digital multi-channel A/D converter and Stack Filter described in [1]. In this case we have multiple analog comparators and instead of using the comparator output directly, the successive approximation register uses the output from a Positive Boolean Function (PBF). On the right, is the all digital version of the idea which is the bit-serial Stack Filter. In this case successive approximation implements the MSB-first binary search for the Stack Filters output value. The red feedback loop contains conditional latching of inputs based on the result so far. 

At the time of publication, Chen observed that successive approximation A/D converters were the most widely used of all known A/D conversion techniques, providing relatively high speeds with a small circuit size. This seems still true today (to which extent I have no clue) but successive approximation A/D converters are available in large numbers in most Field Programmable Gate Arrays - a 2020 Xilix FPGA had 64 successive approximation ADCs providing 14-bit accuracy at 5G samples/s [don't trust me!]. 

[1] Bit-Serial Realizations of a Class of Nonlinear Filters Based on Positive Boolean Functions, Chen K, IEEE Transactions on Circuits and Systems, 36: 785-794, 1989.

## Stack Filters

Stack Filters are generalizations of the median and other order statistics and provide a useful connection between binary domain signal processing and integer domain signal processing. There is a one-to-one correspondence between the set of Positive Boolean Functions (PBF) and the set of Stack Filters. 

![image](https://github.com/pookaPlay/ohm/assets/17442142/d63cd85b-90fb-4442-83ef-32616a4d1056)

The figure shows the relationship for a Stack Filter with three inputs 7, 5 and 2. First, we compare each input to a set of monotonically increasing threshold (or quantization) levels. This produces the stacks of 1's on the left where the height of the stack is equivalent to the integer input. Second, we process each slice (threshold level) of the inputs independently using the same PBF. This produces the stack of ones on the right. The final integer domain output is the height (sum) of the output stack which is guaranteed to be one of the inputs. Note, its guaranteed by the restriction to Positive Boolean Functions. 

In the figure below we show the Stack Filter Integer <-> Binary Domain relationship for the subset of linearly separable positive Boolean functions. This is a linear function with positive weights, applied to binary inputs, and then thresholded (also called a threshold logic gate). 

![image](https://github.com/pookaPlay/ohm/assets/17442142/dd7bf5df-de0f-408a-be28-d96d064a4eba)


[Analog to Digitial Conversion](https://github.com/pookaPlay/ohm/wiki/Digital%E2%80%90to%E2%80%90Analog-Conversion-and-Successive-Approximation)

[Stack Filters](https://github.com/pookaPlay/ohm/wiki/Stack-Filters-and-Weighted-Order-Statistics)

[Is the Classifier itself Continuous or Discrete?](https://github.com/pookaPlay/ohm/wiki/Is-the-machine-learning-model-itself-continuous-or-discrete%3F)