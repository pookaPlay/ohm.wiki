Biases can be understood in terms of feature extraction or embedding... or translations that can be used to center the data within the extents of the representation. The bit-serial stack filter efficiently implements a recursive, uniform thresholding ("grid-ification") of the input space by using time. The picture shows the case for one variable with bit depth K=3. Note, we draw the 1 variable case in 2D because of the mirrored input space. 

![image](https://github.com/pookaPlay/ohm/assets/17442142/be5a5d7c-d279-45fc-9c72-9807dfac0db4)

## Offline Learning Rules 

Given data: 

$$ 
\{x(1), x(2), ..., x(N)\}, x \in R^D
$$

We can accumulate an "outer product" of each sample, across the dataset. For example, the covariance matrix accumulates the pairwise products and averages the value across the dataset:

$$
\begin{bmatrix}
x_1x_1 & \cdots & x_1x_D \\
\vdots & \ddots & \vdots \\
x_Dx_1 & \cdots & x_Dx_D
\end{bmatrix}
$$

For morphological associative memories the matrix is based on pairwise differences:

$$
\begin{bmatrix}
x_1 - x_1 & \cdots & x_1-x_D \\
\vdots & \ddots & \vdots \\
x_D - x_1 & \cdots & x_D - x_D
\end{bmatrix}
$$

The standard Morphological Associative Memory (MAM) calculates the maximum (or minimum) across the dataset. That is, a MAM is defined by D morphological neurons, each with D inputs, for a total of D^2 parameters stored in a matrix B:

$$
b_{ij}=\bigwedge_{n=1}^{N}x_i - x_j
$$

The feed-forward MAM is applied to a new data sample

$$
y = MAM(x)
$$

by updating each of the D neurons: 

$$
y_{i}=\bigwedge_{j=1}^{D}x_i - b_{ij}
$$

Note, if you fed this output back into the MAM as an input then *I'm pretty sure* it outputs the same thing... (it converges in one step). This is partly why the MAM is interesting and potentially useful as an associative memory. 

In experiments we explore a more general model where the Minimum is a special case of a Weighted Order Statistic or Stack Filter. One reason to do this comes from our analogy to the correlation matrix. In that case, we use the mean sample value for each pairwise term. In this case, we use the median sample value for each pairwise difference.




