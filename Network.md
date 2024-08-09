
![image](images/SortNet.png)

In the figure, the data moves from the input on the left to the final output on the right. Each ohm node can take upto 2*(K+1) time steps, where K is the precision (bit-width) of the input. The LSB pass implements addition and takes K+1 steps to maintain full precision and the MSB pass implements the Stack filter and can take upto K+1 additional steps. The node fan-in (F) is an important model parameter. As is the boundary beahvior which could wrap, reflect or have constant value. 

