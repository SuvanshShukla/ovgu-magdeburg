# My notes for Chapter 7

`Nabla (∇)` — Gradient: at this exact point, in which direction does the function increase fastest, and how steeply?

`∇E(w) = 0` - Means that there is no direction you can go where the error will reduce any further.

Q: The book says that stationary points are points where gradient vanishes. How does the gradient vanish at the maxima? Wouldn't `∇E(w)` have the max value? Meaning that error reduction would be greatest in any direction?

Q: if the shape of the error function is so complex, does that imply it is unsolvable or simply just that the solution is not reusable. (reusable in the sense that we can pre-set the weights for other neural networks with the same params and weights)

Q: Doesn't shuffling the data before processing lose out on the information that may have been present in the order? (like seasonality or autocorrelation?). When is it a good idea to keep the order and when not?

Q: How is the gradient of the error function computed from a single data point a **noisy estimate**? Shouldn't it be more exact as we have one point and only so many places/directions we can go from it?

My guess is because the gradient from the full data set would allow us to see further.

Q: What happens if we try to step **outside** of the cup in figure 7.1 (page 211)? (Inward would be toward wA and wB), what about outside the cup? What happens? Is the gradient zero? Infinity? Or is this simply not possible?

Q: I Don't understand how the steep direction corresponds to large eigen values and flat direction corresponds to small eigen values in elliptical error contours. I'm having a hard time visualizing what's going on.

Q: How does changing the order of operations (computing gradient + taking a step then adding momentum) make Nesterov method better for batch gradient descent?

Q: We normalize input values for the Neural Network, so it doesn't get too affected by extremely large or small values, then does this mean that we have  reverse (un-normalize?) the output later so it makes sense? Would reversing the normalization even be possible if we normalize the activation functions of hidden units?

---

Q1: The book says that stationary points are points where gradient vanishes. How does the gradient vanish at the maxima? Wouldn't `∇E(w)` have the max value? Meaning that error reduction would be greatest in any direction?

Q2: Doesn't shuffling the data before processing lose out on the information that may have been present in the order? (like seasonality or autocorrelation?). When is it a good idea to keep the order and when not?

Q3: How is the gradient of the error function computed from a single data point a **noisy estimate**? Shouldn't it be more exact as we have one point and only so many places/directions we can go from it?

Q4: What happens if we try to step **outside** of the cup in figure 7.1 (page 211)? (Inward would be toward wA and wB), what about outside the cup? What happens? Is the gradient zero? Infinity? Or is this simply not possible?

Q5: How does the steep direction correspond to large eigen values and flat direction correspond to small eigen values in elliptical error contours? I'm having a hard time visualizing what's going on.

Q6: How does changing the order of operations (computing gradient + taking a step then adding momentum) make Nesterov method better for batch gradient descent?

Q7: We normalize input values for the Neural Network, so it doesn't get too affected by extremely large or small values, then does this mean that we have  reverse (un-normalize?) the output later so it makes sense? Would reversing the normalization even be possible if we normalize the activation functions of hidden units?
