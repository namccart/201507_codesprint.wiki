The following is the setup guide for DICE Version 1.2. It is very similar to DICE Version 1.3 setup.

[Setting up the DSPCAD Integrative Command-Line Environment: Setup Guide for DICE Version 1.2](http://www.ece.umd.edu/DSPCAD/papers/bhat2014x1.pdf)

A link to LIDE Version 0.2 setup guide is provided as follows:

[Setting up the DSPCAD Lightweight Dataflow Environment: Setup Guide for LIDE Version 0.2](http://www.ece.umd.edu/DSPCAD/papers/jiao2015x1.pdf)

The setup guidelines in two links given is very similar to setup process for DICE Version 1.3 and LIDE Version 1.0


Here is the guide for how to setup LIDE-OCL

Please note that LIDE should be setup before building LIDE-OCL

lideoclbuild is the command for building the LIDE-OCL package

If the platform is Linux or MacOS, there is no need to first set the dlocl_build_command

For other platforms, one could run, for example:
dlocl_build_command=dlocl_build_android
lideoclbuild

If using AMD or NVIDIA GPU, please make sure variable $AMDAPPSDKROOT or $NVSDKCOMPUTE_ROOT is set.


There are also introduction to LIDE and introduction to DICE documents on those websites. They are not updated yet for the new releases but they can help give more background.

Here is the website link:

[DICE: The DSPCAD Integrative Command Line Environment](http://www.ece.umd.edu/DSPCAD/projects/dice/dice.htm)

[LIDE: The DSPCAD Lightweight Dataflow Environment](http://www.ece.umd.edu/DSPCAD/projects/lide/lide.htm)

In case there is any problem with those instructions, please let me know.