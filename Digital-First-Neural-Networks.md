The idea of a “digital first” neural network has a long history starting (perhaps) with John von Neumann’s cellular automata (CA). Cellular Automata are a great starting point since they are very close to what we can make most easily in digital hardware: a homogenous array of simple processing elements with local communication. CA map naturally to a systolic array type computation that keeps all processing elements running at full capacity. 

Note, as the Cellular Automata size increases there is more incentive to look at asynchronous communication patterns. Asynchronous dataflow is a great match for computational neuroscience, graphical models and a wide range of applications. Recent Spiking Neural Network accelerators have evolved into dedicated devices for asynchronous packet-based communication. 

That said, we suggest there is still plenty of room at the bottom and still many opportunities for machine learning to make better use of the digital systolic machines that we have available. These lower-level synchronous devices are most likely to benefit applications close to streaming high sample rate, high density sensors and data sources. 

## Related Work 

An incomplete list of some of the related work. 

### Morphological Networks and Tropical Geometry

Most relevant are Morphological Neural Networks, Min-Max Neural Networks and other methods that came out of non-linear digital signal processing. Tropical geometry (sub-field of “algebraic geometry”) could be a more modern/general view of the lattice and set theory math that was used in non-linear signal processing:
* [Maragos review paper](https://ieeexplore.ieee.org/abstract/document/9394420) and [talk on the topic](https://www.youtube.com/watch?v=mDheYMtRM28).
* [Application to ReLU Deep Nets](https://proceedings.mlr.press/v80/zhang18i/zhang18i.pdf) 

### Binary (or Binarized) Neural Networks

This is a shorter-term, very active area of research: take existing foundation models and compress them to reduce computation. Maragos et. al. show promising results using tropical geometry for this problem.   

### Stochastic Bit Stream Neural Networks and Spiking models

Very similar in spirit to OHM, but typically start with an inefficient representation i.e. O(N) (in time) instead of the O(logN) achieved with binary encoding. 

### EEXIST and the Cell Matrix

[EEXIST](https://songlinesystems.com/) focuses on a continuous space and time model that has a lot in common with OHM. From a Neural Network perspective EEXIST has an inspirational unsupervised adaptation rule!

### Recent and Random
* [KAN Networks](https://arxiv.org/html/2404.19756v1) also focus on learning the nonlinearity with fixed summation as the only multi-input operation. 
* [Bit-Serial Adder trees](https://dl.acm.org/doi/pdf/10.1145/3490422.3502352) from  FPGA ’22, Multi-input Serial Adders for FPGA-like Computational Fabric, Herman Schmit, Matthew Denton
