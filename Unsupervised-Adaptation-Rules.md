### PTF Threshold Update

Options for updating this threshold include:
1. We could use the sign of the Stack Filter's output to drive the PTF and update after each sample. 
2. Each sample has K-bits and we could use all K bits to help make the decision: only update if #1's > #0's.
3. Similar to option 1, but in the binary domain, the PTF only updates on the 1st (MSB) of the K time steps. 
4. Similar to 3, but the PTF updates on every time step.

Note for options 3 and 4, we are changing the PTF during the succussive approximation and so the Stack Filter output is no longer guaranteed to be one of the inputs. Case 3 is an example of a Generalized Stack Filter. For case 4, we need additional constraints on how the threshold changes to satisfy the stacking constraints.  
   
Rule 2 will find the threshold value for which the expected output of the PTF over a particular dataset is approximately 50%. This might actually be reasonable if the dataset is uniformly distributed across its full extent. This is because the Stack Filter output is one of the inputs, and each bit represents 50% of the input space. 

We note that these statistics are not changed by the two cases mentioned previously: 
1. Sign extending data to underutilized MSBs introduces equal numbers of 1's and 0's. 
2. Clipping leads to an equal increase in the number of samples that are "all 1" or "all 0" (the max and min extents). 

### PTF Weight Update

Depending on the data the threshold will go on random walks of various lengths, and eventually run into the threshold's extent. The family of Stack Filters defines extents for the threshold at a minimum of T=0 and a maximum of T=TMax=Sum(weights)-1. Outside of this range the Stack Filter output will not necessarily be one of the inputs. We enhance the update rule to keep the threshold within this range:
* When the threshold is 0, and the update is to decrease, increase the weight associated with the MAX input. 
* When the threshold is TMax-1, and the update is to increase, increase the weight associated with the MIN input. 

Note that the maximum threshold depends on the total weight so increasing any weight increases the thresholds extent or dynamic-range. In the update rule, the MAX and MIN samples are the Stack Filter output when the threshold value is at the extents. 

### BIAS Weight Update

Potential directions include:
1. Use the bias to help differentiate identical inputs. Identical (or redundant) inputs mean there is never one input remaining and therefore the ohm node will take the full K time steps (bits).

2. Bias updates help maintain a steady state associated with sample statistics. This could be an online version of batch learning ideas assoicated with the median. 

3. Bias parameters could be exemplar/example based. This is basically 2 but with slightly different motivation and perhaps just the min/max associative memory approach.



