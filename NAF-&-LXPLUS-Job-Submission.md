Native support for job submission to NAF to our jobsub tool has beed added. This allows to batch process hundreds of runs in parallel with ease. Just one (or two) additional command line arguments for jobsub are necessary, all existing jobsub features are supported.

NAF submission
----

To run a job on the NAF, log into your favourite NAF job submission machine, prepare your EUTelescope installation and data and run jobsub for all jobs to be submitted:
```
jobsub <other options> --naf qsubparameters.dat <step> <runs>
```
where the `qsubparameters.dat` is your NAF job configuration file. A sample file with explanations for all settings that might be relevant for your testbeam analysis can be found in the directory `jobsub/examples/naf-submission`. Obviously you can just copy that file anywhere and adjust it to your needs (more RAM, more CPU time, other node architecture...)

The `subdir` option
----

If you are running "problematic" processors such as alignment using Millepede-II which still hast the problem of always producing an output file with the same name, there is an additional switch available from now on:
```
jobsub <other options> --subdir <step> <runs>
```
forces jobsub to produce subdirectories for every job and execute Marlin from therein. This ensures the `millepede.res` files are correctly stored and read for every run separately. This feature is available for both normal execution and NAF submission.

Both new options are also documented in the jobsub help text.

LXPLUS submission
---
In principle the two functions are very similar, just the tool is different (SGE qsub vs IBM bsub) and thus the parameters to be supplied. Also how things are executed changes a little. An exemple parameter file is located at `jobsub/examples/lxplus-submission/bsubparameters.cfg`.


Have fun batch-processing your data!
Bugs and problems with jobsub to me (Simon), bugs and problem swith NAF to the NAF support.

/Simon