# Not-yet-official instructions for ups-friendly DAQInterface

*Instructions last modified Sep-5-2017. Valid for DAQInterface commit
29e0f911fd413834df8c2ac8924243e9d2aff7e9*

-Clone artdaq-utilities-daqinterface, and cd into it. In one terminal:

    git checkout feature/daqinterface_for_ups
    emacs -nw docs/settings_example # And set productsdir_for_bash_scripts here
    emacs -nw docs/config.txt # And set DAQ directory
    export DAQINTERFACE_USER_SOURCEFILE=$PWD/docs/user_sourcefile_example
    . source_me
    DAQInterface

  
and then in a second terminal, cd into artdaq-utilities-daqinterface,
and

    export DAQINTERFACE_USER_SOURCEFILE=$PWD/docs/user_sourcefile_example
    . source_me
    just_do_it.sh 0

To run using a package different than artdaq-demo, you can use
docs/settings_example and docs/known_boardreaders_list_example as a
template off of which to develop your experiment-specific control files.
Then, you can use docs/user_sourcefile_example as a template for your
experiment-specific sourceable, where really, all you need to do is set
the DAQINTERFACE_SETTINGS and DAQINTERFACE_KNOWN_BOARDREADERS_LIST
environment variables to refer to the files you just made, and either
set DAQINTERFACE_FHICL_DIRECTORY to IGNORED (if you’re using the
database) or to the directory on the local filesystem which contains the
FHiCL configuration subdirectories a la 35ton.

*Updates from Sep-7-2017 which include DAQInterface commit
d764444056d1c343adfe88ab91700aac23e3dfc6*

In one terminal:

    git clone ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface <name of directory which doesn't already exist>
    mkdir <name of another directory which doesn't already exist>
    cd <name of another directory which doesn't already exist>
    cp -p <name of directory which doesn't already exist>/docs/user_sourcefile_example .
    emacs -nw user_sourcefile_example  # Basically, make sure the environment variables point to valid .settings, .components.txt, etc. 

Now create a “mock” DAQInterface ups setup, using this template, and
save it in <ups_setup>:

    # JCF, Sep-6-2017

    # This script, when sourced, is meant to simulate how the environment would change after DAQInterface was set up as a ups product

    export DAQINTERFACE_VERSION=1.0
    export DAQINTERFACE_DIR=<name of directory which doesn't already exist>

    export PATH=$DAQINTERFACE_DIR/bin:$PATH

  
and now in both this terminal and a second one, do the following:

    cd <name of another directory which doesn't already exist>
    . <ups_setup>
    export DAQINTERFACE_USER_SOURCEFILE=$PWD/user_sourcefile_example

  
You can now launch DAQInterface in one terminal and send it commands in
the second.  
You can also play around with not setting up the mock ups, and switching
between using artdaq-database and the local filesystem for FHiCL
document retrieval.
