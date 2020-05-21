* What is the drawback of representation learning techniques like node2vec/deepwalk?
- These techniques involve multi-step pipeline involving random walk generation and semi-supervised training where each has to be optimized separately.

* How neural networks are used for graph representation learning?
- We pass the data through a neural network to predict node labels in a semi-supervised manner. By backpropagation we update the weights of the NN and in doing so we have a network where the activations can be used as features of  the nodes