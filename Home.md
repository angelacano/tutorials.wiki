
# Tutorials

## How to run LogCombiner in Albiorix

1. Create an sge file including the following two lines (see an example here https://github.com/angelacano/tutorials/blob/master/LogCombiner.sge):

`module load Beast/v1.8.4`

`logcombiner -trees -burnin 1000000 -resample 20000 input_1.trees input_2.trees output.trees`

In this example:

* the Beast version is Beast 1.8.4, but other versions could be used. Check the versions available in Albiorix with `module avail`

* the flag -trees should be used when .trees files are going to be combined. If you want to combine .log files do not use this flag.

* the burnin is the number of samples to be excluded times the sampling frequency. So, if you want to exclude the first 100 samples and you were sampling every 10000 generations, then your burnin should be 100 x 10000 = 1000000.

* the resample value should be a factor of your original sampling frequency. So, 10000 x 2, 10000 x 3, 10000 x 4 ...

for more options execute `logcombiner -help`

the input files can be .log files or .trees files resulting from one or several Beast analyses

2. submit your job with `qsub LogCombiner.sge`