
![image](https://github.com/user-attachments/assets/a94aac18-4b10-43f8-9103-f59959aef0b1)

Memory is shown in square blocks. Computation is shown in circles. In this picture there are 3 inputs, where each input associates 3 variables: x (the data), b (a bias) and Switch (control). The data and bias are 2’s complement and arrive in least-significant-bit (LSB) order. Switch=1 during the least significant bit time-step. It resets the C and S control registers associated with that input and initiates a ‘Switch’ on the input stack. The C control register is the carry bit in the bit-serial adder (+). The S register is the ‘sticky’ latch in the bit-serial Stack Filter (PBF). A threshold logic gate sums the Sticky bits and compares to a threshold to determine when to initiate a ‘Switch’ on the output stack. Setting the threshold to N-1 means the output will switch when there is only one input with a non-zero sticky bit, and this corresponds to the output of the Stack Filter. Note that if there are duplicate inputs, and the Stack Filter selects that input, then there will be multiple non-zero sticky bits and the output stack will not switch without a lower threshold.  


