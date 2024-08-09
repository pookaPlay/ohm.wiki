# Ordered Hypothesis Machines

[Background]{#background}

[Related Work](https://github.com/pookaPlay/ohm/wiki/Digital-First-Neural-Networks)

[Dataflow](https://github.com/pookaPlay/ohm/wiki/Dataflow)

[Node](https://github.com/pookaPlay/ohm/wiki/Node)

[What is the point exactly?](https://github.com/pookaPlay/ohm/wiki/The-Point)

[References]()

# Background {#background}

## Analog to Digitial Conversion

The main component in the OHM node, is a bit-serial circuit for Stack Filters introduced by Chen [1]. They describe their circuit as an extension, or generalization, of Successive Approximation analog-to-digital conversion. We try to summarize their narrative here because it's so cool, but check out the paper. 

![image](https://github.com/pookaPlay/ohm/assets/17442142/f724bc27-cc0a-4223-be71-662077bc14e3)
[1] Bit-Serial Realizations of a Class of Nonlinear Filters Based on Positive Boolean Functions, Chen K, IEEE Transactions on Circuits and Systems, 36: 785-794, 1989.

The idea behind the successive approximation ADC on the left is to perform a binary search to match the analog input value to an incrementally constructed representation as a binary string. This process is controlled by the successive approximation register and proceeds most significant bit (MSB) first. The analog input signals must be sampled-and-held for the K clock cycles required to produce a K-bit binary encoding. In the middle of the figure is a hybrid analog/digital multi-channel A/D converter and Stack Filter described in [1]. In this case we have multiple analog comparators and instead of using the comparator output directly, the successive approximation register uses the output from a Positive Boolean Function (PBF). On the right, is the all digital version of the idea which is the bit-serial Stack Filter. In this case successive approximation implements the MSB-first binary search for the Stack Filters output value. The red feedback loop contains conditional latching of inputs based on the result so far. The delta symbol components represent "sticky" latches - an important piece of logic in the Stack Filter bit-serial circuit. 

At the time of publication, Chen observed that successive approximation A/D converters were the most widely used of all known A/D conversion techniques, providing relatively high speeds with a small circuit size. This still *seems* true today but successive approximation A/D converters are available in large numbers in most Field Programmable Gate Arrays - a 2020 Xilix FPGA had 64 successive approximation ADCs providing 14-bit accuracy at 5G samples/s [don't trust me!]. 

## Stack Filters

Stack Filters are generalizations of the median and other order statistics and provide a useful connection between binary domain signal processing and integer domain signal processing. There is a one-to-one correspondence between the set of Positive Boolean Functions (PBF) and the set of Stack Filters. 

![image](images/StackFilter.png)

The figure shows the relationship for a Stack Filter with three inputs 7, 5 and 2. First, we compare each input to a set of monotonically increasing threshold (or quantization) levels. This produces the stacks of 1's on the left where the height of the stack is equivalent to the integer input. Second, we process each slice (threshold level) of the inputs independently using the same PBF. This produces the stack of ones on the right. The final integer domain output is the height (sum) of the output stack which is guaranteed to be one of the inputs. Note, its guaranteed by the restriction to Positive Boolean Functions. 

In the figure below we show the Stack Filter Integer <-> Binary Domain relationship for the subset of linearly separable positive Boolean functions. This is a linear function with positive weights, applied to binary inputs, and then thresholded (also called a threshold logic gate). 

![image](images/WosFilter.png)

## Is the Classifier itself Continuous or Discrete?

The table gives an OHM centric view of machine learning methods for binary classification. The analogy, which starts with generalizations of the median and how they parallel generalizations of the mean, was stolen from [Arce]. The analogy really only applies to real-valued Binary classification problems:  problems where the x inputs are real-valued and the y output is one of two classes {0,1}. For these machine learning problems, classifiers typically fall into one of two types:
1. Continuous classifiers use a real-valued function and then threshold the function to produce a class output. 
2. Discrete classifiers use some method to partition the input space and then store, or assign, class labels to each partition. 

As per usual with discussions of continuous and discrete things, it's never quite that simple and the approaches are closely related. Successful algorithms often use a combination of both approaches to mitigate different sources of error e.g. random forest type classifiers. 

[[images/DiscreteClassifiers.png]]

## Publications

[Weighted order statistic classifiers with large rank-order margin](https://github.com/pookaPlay/ohm/blob/main/doc/pubs/wosc.pdf), R. Porter, D. Hush, D. Eads, J. Theiler, International Conference on Machine Learning, ICML-2003.

[Stack Filter Classifiers](https://github.com/pookaPlay/ohm/blob/main/doc/pubs/OhmTechReport.pdf), R. Porter, B.G. Zimmer and D. Hush, International Symposium on Mathematical Morphology. 2009. 

[Ordered Hypothesis Machines](https://github.com/pookaPlay/ohm/blob/main/doc/pubs/OhmJMIV.pdf), B.G. Zimmer, D. Hush, and R. Porter, Journal of Mathematical Image and Vision, DOI:10.1007/s10851-011-0293-z, 2011.

[Error Minimizing Algorithms for Nearest Neighbor Classifiers](https://github.com/pookaPlay/ohm/blob/main/doc/pubs/OhmNN.pdf), R. Porter, D. Hush, and B.G. Zimmer. in Proceedings of the SPIE. San Francisco. 2011. 

[Links Between Binary Classification and the Assignment Problem in Ordered Hypothesis Machines](https://github.com/pookaPlay/ohm/blob/main/doc/pubs/OhmAssignment.pdf), R. Porter, B. G. Zimmer, Proceedings of SPIE, Image Processing: Machine Vision Applications VIII, 2014.




