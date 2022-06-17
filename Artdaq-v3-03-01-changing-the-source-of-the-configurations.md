# Artdaq v3 03 01 changing the source of the configurations

# Changing the source of the configurations

*To return to the main DAQInterface wiki, click [[
daqinterface_v3_03_01_instructions \| here ]]*

In the previous examples on this wiki, the FHiCL configuration used was
found in DAQInterface’s simple_test_config directory on the local
filesystem. However, other options are available, they just require some
edits to the user sourcefile. Open this file (user_sourcefile_example,
if you’ve gone through the instructions on this wiki), and take a look
at the line

    export DAQINTERFACE_FHICL_DIRECTORY=$DAQINTERFACE_BASEDIR/simple_test_config

  
If you want to use another directory on the local filesystem which
contains FHiCL configurations, point DAQINTERFACE_FHICL_DIRECTORY to it.
And if you want to use artdaq-database, do two things. First set
DAQINTERFACE_FHICL_DIRECTORY to “IGNORED”. Then go to the bottom of the
file, and replace the line

    echo "Put code here which sets up the database environment"

  
with whatever setup commands are needed to set up the database. For info
on the artdaq database, you can take a look at its wiki,
https://cdcvs.fnal.gov/redmine/projects/artdaq-database/wiki, or contact
its creator, Gennadiy Lukhanin, at lukhanin@fnal.gov.
