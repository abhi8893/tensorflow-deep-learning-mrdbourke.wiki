Just like *top-1*, and *top-n* accuracy where we evaluate the prediction as correct if the true label lies in the top-n activations, can we define another performance metric, where we calculate the average *n* of the position of the correct label in the softmax probabilities.

* Lower the *n*, better is the model's performance.