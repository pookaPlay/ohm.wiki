One of the key components in the OHM node, is a bit-serial circuit for [Stack Filters](https://github.com/pookaPlay/ohm/wiki/Stack-Filters-and-Weighted-Order-Statistics) introduced by Chen [1]. They describe their circuit as an extension, or generalization, of success approximation analog-to-digital conversion. We try to summarize their narrative here because it's so cool, but readers should check out the paper. 


![image](https://github.com/pookaPlay/ohm/assets/17442142/f724bc27-cc0a-4223-be71-662077bc14e3)

The basic idea behind the A/D converter (left in the Figure) is to perform a binary search to match the analog input value to an incrementally constructed representation as a binary string. This process is controlled by the successive approximation register and proceeds most significant bit (MSB) first. The analog input signals must be sampled-and-held for the K clock cycles required to produce a K-bit binary encoding. In the middle of the Figure is a hybrid analog/digital multi-channel A/D converter and Stack Filter proposed by Chen. In this case we have multiple analog comparators and instead of using the comparator output directly, the successive approximation register uses the output from a Positive Boolean Function (PBF). 

On the right, we show the digital version of the bit-serial Stack Filter, which is the main focus of our work. In this case, the successive approximation register logic simplifies and can be incorporated directly into the digital comparator associated with each input. Here the x_i are binary strings and Δ indicated the thresholding at the current level L_j, the b_i are the binary outputs of the thresholding and the PBF is applied to the string (b_1,…b_D). The red feedback loop calculates the new threshold level from the current value in the successive approximation register.

At the time of publication, Chen observed that successive approximation A/D converters were the most widely used of all known A/D conversion techniques, providing relatively high speeds with a small circuit size. This seems still true today (to which extent I have no clue) but successive approximation A/D converters are available in large numbers in most Field Programmable Gate Arrays - a 2020 Xilix FPGA had 64 successive approximation ADCs providing 14-bit accuracy at 5G samples/s [don't trust me!]. 

[1] Bit-Serial Realizations of a Class of Nonlinear Filters Based on Positive Boolean Functions, Chen K, IEEE Transactions on Circuits and Systems, 36: 785-794, 1989.

