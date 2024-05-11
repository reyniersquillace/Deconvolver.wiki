In order to train a model, clone this repo and then type:

`python3 [training program] [./path/to/training/data] [architecture OR name of file to write to]`

The options for training programs are `PeakLNN.py`, `PeakMLP.py`, and `GammasMLP.py`. The third optional argument changes depending on which approach you are using. For `PeakLNN.py`, which identifies the location of a main peak, the third argument should represent the architecture chosen, which should be either `LNN_preset` or `LNN_dynamic`. The former is a preset architecture of linear layers decreasing by a factor of 2 each time, while the latter is a dynamic structure that uses `optuna`'s functionalities to evaluate the appropriate architecture size. 

For `PeakMLP.py` and `GammasMLP.py`, the third argument is the same: the name of the file to write to. Each program will automatically place the output in the `pickle_jar`, where the `.pkl` files live. It will also return a plot of loss progression. The difference between these two programs is that `PeakMLP.py` identifies the locations of peaks in the input pulse profile, while `GammasMLP.py` identifies the FWHM of subpulses. 