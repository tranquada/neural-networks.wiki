An activation function is a non-linear function that transforms a set of input values and weights into a new output. Alternatively, an activation function takes the total input and produces an output for the node given some threshold.

<img src="https://image.ibb.co/nwyn0x/Activation_Function.png" alt="Activation_Function" border="0">

- a^i_j represents the activation of the _j_ th neuron in the _i_ th layer. Note that the superscript corresponds to the layer number and the subscript corresponds to the neuron number within the layer.

- _a^(i-1)_k_ is the activation of the _k_ th neuron in the _i-1_ th layer.

- _sigma_ represents an "activation function". More on this later, but it is a function that can transform the activation of neurons. The simplest activation function is the linear activation, _f(x) = x_.

- _w\(jk)^i_ represents the weight of the activation in the _k_ th neuron in the _i-1_ layer to the _j_ th neuron in the _i_ th layer. So, _j_ is the destination neuron in the _i_ layer. _k_ is the departure neuron in the previous layer.

- _b^i_j_ is the "bias" of the _j_ th neuron in the _i_ th layer. The bias adds a constant to the value of the activation.


Simplified form:

<img src="https://image.ibb.co/fzN0nc/Simple_Activation_Function.png" alt="Simple_Activation_Function" border="0">

## Common activation functions:
* Rectified Linear Unit (ReLU): f(x) = max(0,x)
* Softmax: f(x) = 

## Reference Sources
[Wikipedia](https://en.wikipedia.org/wiki/Activation_function)