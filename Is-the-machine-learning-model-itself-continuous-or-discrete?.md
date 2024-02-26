![image](https://github.com/pookaPlay/ohm/assets/17442142/cacda0dd-ed8a-4451-875d-5254a57aae28)

An OHM centric view of machine learning for binary classification. The analogy, which starts with generalizations of the median and how they parallel generalizations of the mean, was stolen from [Arce]. We only consider real-valued Binary classification problems:  problems where the x inputs are real-valued and the y output is binary {0,1}. For these machine learning problems, classifiers typically fall into one of two types:
1. Continuous classifiers use a real-valued function and then threshold the function to produce a binary output. 
2. Discrete classifiers use some method to partition the input space and then store, or assign, class labels to each partition. 

As seems usual with continuous and discrete things, it's never quite that simple and the approaches are closely related. Successful algorithms often use a combination of both approaches to mitigate different sources of error e.g. random forest type classifiers. 

