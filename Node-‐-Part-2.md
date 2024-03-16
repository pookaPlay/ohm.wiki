Given how similar the dataflow architecture is for both LSB and MSB computations, we compare what the computational blocks look like. 

![image](https://github.com/pookaPlay/ohm/assets/17442142/be9add03-aa7d-4de8-ad51-7ba4cb821661)

For 2 inputs both circuits can be described by the functional diagram in the top-left. Z is a 1-bit local state and f and g are Boolean functions. For the LSB adder, Z is the carry-bit. For the MSB computation, Z is the "sticky latch" and f is any Positive Boolean Function. 

On the right in the figure is what happens when you add more inputs to the MSB computation: the local state is associated with a particular input and each new input adds an additional bit (O(D)). This is different to how the LSB computation scales with fan-in which requires O(logD) additional bits for the adder tree. 

[Inside the PBF](https://github.com/pookaPlay/ohm/wiki/Node-%E2%80%90-Part-3)
