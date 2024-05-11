I've tested this program a lot in a lot of different ways. First, I performed three tests using the real pulse profiles in `tests`. The results for the call to `PeakMLP.py` were:

`test1.npy` : PeakMLP predicted peaks at [331 512 522 647 678]

`test2.npy` : PeakMLP predicted peaks at [426 431 433 437 440 464 470 476 481 482 486 528 551 562], probably because this profile is very noisy

`test3.npy` : PeakMLP predicted peaks at [427 453 461 569 571 581]

The two cleaner profiles have far fewer peaks flagged, indicating PeakMLP has been successfully trained to identify peaks, although it has not been trained to distinguish between real peaks and noise.

I then tested both <a href="https://github.com/reyniersquillace/Deconvolver/blob/master/tests/MultiPeakTest.out">PeakMLP</a> and <a href="https://github.com/reyniersquillace/Deconvolver/blob/master/tests/GammaTest.out">GammasMLP</a> using the auto-generated test function in `Call.py`. The outputs are in the `tests` directory. By far and away, GammasMLP is the best-performing of all the neural networks I wrote for this project. 

I also tested my PeakLNN functions using the auto-generated testing function. The <a href="https://github.com/reyniersquillace/Deconvolver/blob/master/tests/SinglePeakTest.out">outputs</a> are also in `tests`.

I then tested my PeakLNN and my PeakMLP trained on 20,000 samples on the same single-component pulse which had been rolled to have a peak at bin 612. PeakMLP understood that the spectrum was a pstronger in the second half of the phase-space, predicting peaks at [512 589 610 624 646 710 711]. Meanwhile, PeakLNN was a bit confused, with a prediction of 0.185 +/- -0.001 (out of 1 in phase-space, not bins). MLP is definitely the right choice for this problem!