Welcome to the Deconvolver wiki!

This repo contains a set of neural networks trained to identify sub-pulse features in radio transient-style periodic profiles. It was designed for the final project in Shane Davis' graduate Computational Astrophysics class at the University of Virginia. 

I have included several different models for different uses:
* The regression implementation allows for a flexible input. These models, which include both a deep learning LNN and a shallower RNN, can take complex profiles of any bin length. 
* The multilayer perceptron model (MLP) is a classifier for radio transient analysis. It operates under the assumption that there are 1024 bins, the standard throughout time-domain radio astronomy. I advise the use of the classifier models where possible. 

