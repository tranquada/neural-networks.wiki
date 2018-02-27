![Neuron Activation Function](https://ibb.co/ip3y7c)

- $a_j^i$ represents the activation of the $j$th neuron in the $i$th layer. Note that the superscript corresponds to the layer number and the subscript corresponds to the neuron number within the layer.

- $a_k^{i-1}$ is the activation of the $k$th neuron in the $i-1$th layer.

- $\sigma$ represents an "activation function". More on this later, but it is a function that can transform the activation of neurons. The simplest activation function is the linear activation, $f(x) = x$.

- $w_{jk}^i$ represents the weight of the activation in the $k$th neuron in the $i-1$ layer to the $j$th neuron in the $i$th layer. So, $j$ is the destination neuron in the $i$ layer. $k$ is the departure neuron in the previous layer.

- $b_j^i$ is the "bias" of the $j$th neuron in the $i$th layer. The bias adds a constant to the value of the activation.

## Reference Sources
[Wikipedia](https://en.wikipedia.org/wiki/Activation_function)