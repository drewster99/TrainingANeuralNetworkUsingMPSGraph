# Training a Neural Network using MPS Graph

Train a simple neural network digit classifier.

## Overview

The sample code describes how to write a neural network using [`MPSGraph`](https://developer.apple.com/documentation/metalperformanceshadersgraph/mpsgraph) and how to train the network to recognize a digit in an image.
The app trains a network for 300 iterations on a batch size of 40 images.
The sample demonstrates how to set up the weights and biases for training using data sources, including how to initialize and update weights.
It also shows you how to validate the network using a test dataset.

- Note: This sample code project is associated with WWDC 2020 session [10677: Build customized ML models with the Metal Performance Shaders Graph](https://developer.apple.com/wwdc20/10677/).

You can use any dataset of your choice to train this model.
The following dataset works well for this purpose:

[MNIST Dataset](http://yann.lecun.com/exdb/mnist/)

Note that Apple doesn't own the copyright to this dataset nor makes any representations about the applicable terms of use for this dataset.

If you choose to use this dataset, the sample includes a script that downloads it from that location and passes it as input to the model.



## Configure the Sample Code Project

This sample requires the following system and software configuration:

* macOS 11 or later
* iOS 14 or later
* Xcode 12 or later
