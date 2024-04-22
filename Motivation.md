#The Problem with Spikes
Large commercial and government investment has led to a narrowing of digital neuromorphic computing research to spiking neural networks. Spiking neural networks, which began as a mathematical model of biological neurons in computational neuroscience, are very different to the neural networks that are at the forefront of machine learning, and very different to the neural networks that would run most efficiently in digital hardware. “Spiking” as a model characteristic is attractive in terms of its potential for low-power communication, but so is single-bit precision. We suggest the important unanswered question for digital neuromorphic computing is: what type of neural network can best support next generation machine learning and make optimal use of the digital resources at hand?

Basically, we want greater interest and exploration of...

The idea of a “digital first” neural network has a long history starting (perhaps) with John von Neumann’s cellular automata (CA). Cellular Automata are a great starting point since they are very close to what we can make most easily in digital hardware: a homogenous array of simple processing elements with local communication. CA map naturally to a systolic array type computation that keeps all processing elements running at full capacity. 

Note, as the Cellular Automata size increases there is more incentive to look at asynchronous communication patterns. Recent Spiking Neural Network accelerators have evolved into dedicated devices for this type of "high-level" computation. Asynchronous packet-based communication is a great way to approach computational neuroscience, graph neural networks and graphical models and these devices, and the research that comes out of using them, will help in a wide range of applications. 

That said, we suggest there is still plenty of room at the bottom and still many opportunities for machine learning to make better use of the digital systolic machines that we have available. These lower-level synchronous devices are most likely to benefit applications close to streaming high sample rate, high density sensors and data sources. 

#Related Work
(https://github.com/pookaPlay/ohm/wiki/Related-Work)

