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

The standard Morphological Associative Memory calculates the maximum (or minimum) across the dataset. 


