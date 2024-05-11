The multi-layer perception classifier peak finding model has a tendency to underfit. For my test dataset of 4000 pulses, 55% of them were underfit, while 26% of them were overfit and a measly 18% identified the correct number of peaks. 

The 10k and 20k multi-peak classification models were trained on data where there is always a peak at the middle of the bin. This can be averted by centering all synthetic data via the Princeton Convention, as was done before training for the 10k multi-peak model. 

All models were trained on noiseless data. My initial reasoning for this was to start out simple, but in retrospect I wish I had trained them on noisy data from the get-go. I don't have time to retrain everything because they take a very long time to run, but that would be an easy fix.

