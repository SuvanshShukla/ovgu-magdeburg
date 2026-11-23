# My Notes from Chapter 9

Q1. The book says - "In practice, we find that the best generalization results are almost always obtained by using a larger network combined with some form of regularization". How and Why? (Is this not replicable with a smaller network?)

Ans - Simple models with high bias are unable to capture the variation in the underlying data generation process, whereas highly flexible models with low bias are prone to over-fitting leading to poor generalization.

Q. The book gives the following example: "The identity of an object is generally independent of its location within the image", then says that this is translation invariance? Isn't this also a kind of inductive bias? What exactly is the difference between the two?

Q. In this statement - "the regularizer penalizes the gradient of the network output with respect to the input variables projected onto the direction of transformation", does it mean that the gradient obtained is stretched or expanded due to the transformation? If so how is that a direction?

Q. How is this possible - "equivariance can hold if the transformation applied to the output is different to that applied to the input".

Q. I understand how a residual connection may help with resolving vanishing gradient problem but how does it also solve exploding gradient?

Q. Why only take the mean of different models? Wouldn't the statistical mode be better for classification tasks, seeing as it would mean more of the trained models agree on the same class?

