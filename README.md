# nn-backprop

Backprop is an algorithm to efficiently calculate the gradient at each node in the computation graph by starting from the output and going backwards one level (or edge) at a time through the graph, by applying the chain rule in calculus incrementally

Automatic Differentiation is the software implementation of backpropagation - the recursive application of chain rule backwards through the computation graph

Here we have two notebooks with detailed notes:

1. micrograd_from_scratch.ipynb - In this notebook we implement code to run backpropagation algorithm on a computation graph of scalar values (and not tensors).
 
2. micrograd_for_tensors.ipynb - In this notebook we breakdown backward pass for tensors and calculate each of them manually to understand the mechanics of backpropagation of tensors and matrices when they go through dot product, sum, max, tanh, normalization in forward pass

They folow Andrej Karapathy's lecture 
- Building micrograd https://www.youtube.com/watch?v=VMj-3S1tku0&list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ&index=1
- Becoming a Backprop Ninja : https://www.youtube.com/watch?v=q8SA3rM6ckI&list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ&index=5
