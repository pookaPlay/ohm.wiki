This is a sandbox for playing with machine learning ideas in space, time and precision. This is a list of directions (past, present and future) that still seem interesting. 

## Playing with precision

* The "Bit-Serial Binary-Encoded Stack Filter" is most efficient for D >> K (compared to Stack Index Filter)

| Function | Weights   | Ticks Above | Ticks Below |
| -------- | --------  | ----------- | ----------- |
| MAX      | W=1, T=1  | 1           | 1+log(D)      |
| MED      | W=1, T=D/2| D/2         | 1+log(D)      |
| MUX      | W=D, T=D  | 0           | log(D)+log(D) |

## Unsupervised Adaptation rules

* PTF Updates: These are sub-threshold (within byte) updates. Threshold and Weight parameters play different roles here.   

* Bias Weight Updates: 

## Associative Memory 

* Simple (one pass) memorization rules for learning Bias parameters. 

## PTF Learning
* Lots of prior work


