In order to use a model, clone this repo. Then, in your command line, type:

`python3 Call.py [./path/to/model] use [./path/to/pulse/profile]`

I have uploaded the three (real) pulse profiles I used as my test cases to the directory `tests`. 

If you want to generate your own profiles to see how well the model lines up with what you feed into it, then type:

`python3 Call.py [./path/to/model] test [n_test]`

where `n_test` is the number of pulses you want generated. This will give you information about the model accuracy. 