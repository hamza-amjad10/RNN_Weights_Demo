# RNN Example in Keras / TensorFlow

This repository demonstrates a **SimpleRNN** example using Keras/TensorFlow. The model:

- Uses a **SimpleRNN** layer with 3 hidden neurons
- Input shape = `(timesteps=4, input_dim=5)`
- Hidden activation = ReLU
- Followed by a **Dense output layer** with sigmoid activation (binary output)

## Features

- Print RNN weights:
  - Input → Hidden (Wxh)
  - Hidden → Hidden (Whh)
  - RNN bias
  - Dense weights and bias
- Displays shapes and actual numeric values of the weights

## How to Run

1. Clone this repo:

git clone [<repo_url>](https://github.com/hamza-amjad10/RNN_Weights_Demo.git)

