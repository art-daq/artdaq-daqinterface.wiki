# Preparing DAQInterface for Your Experiment

**Under construction -JCF, May-21-2018**

*n.b. This wiki assumes you’ve already gone through the main
DAQInterface wiki, [[Artdaq-daqinterface]]*

The main DAQInterface wiki, for the purposes of speed and simplicity,
assumes that you’re trying to run a DAQ using artdaq-demo. However, for
your experiment, you’ll be using a different package, likely with a name
such as <name of your experiment>-artdaq. For the purposes of this
section, we’ll assume the name of your package is just
experiment-artdaq, which has an immediate dependency on artdaq and a
package we’ll call experiment-overlays.

The approach we’ll take is to look at what needs to be changed for each
step of running the DAQ.

## The settings file

When you launch DAQInterface, it reads in the settings file, which it
takes to mean the file referred to by the DAQINTERFACE_SETTINGS
environment variable. The settings file described on the main wiki has
the following line:

    package_hashes_to_save: [ artdaq-demo, artdaq-core-demo, artdaq ]

  
What this tells DAQInterface to do is to look for git repositories in
the same directory as the setup file specified by “DAQ setup script” as
covered in the section on the boot file. The repositories are expected
to have the names srcs/artdaq_demo, srcs/artdaq_code_demo, and
srcs/artdaq; it’s not a typo that underscores are used. On the start
transition, when DAQInterface creates the run record, it will save the
git commit hashes of the repositories requested. If, however, a
repository doesn’t exist, DAQInterface will print an error and put
itself back into the “Stopped” state. Assuming that your
experiment-artdaq work area uses local builds of experiment-artdaq and
experiment-overlays, you’ll want to edit the previous line to look like
the following:

    package_hashes_to_save: [ experiment-artdaq, experiment-overlays ]

  
Of course, if your experiment-artdaq area doesn’t actually contain a
local build of experiment-artdaq, and you set it up as a ups product,
you’ll want to set package_hashes_to_save to an empty list.

Other things you will probably want to consider when tailoring your
settings file to the experiment include increasing the maximum fragment
size, reducing or increasing the timeouts for BoardReaders depending on
how the fragment generators are implemented, and deciding whether you
want to define where output **.root files are written to by manually
setting the fileName parameter of art’s RootOutput module, or by setting
an override directory in settings. If you decide to override, of course,
advertise this to your collaborators so they’re not confused by**.root
files not appearing where they expect them to based on the fileName
parameter.

## The boot file

The most obvious edit to make to the boot file is to set “DAQ setup
script” to a script which sets up experiment-artdaq, rather than
artdaq-demo. You’ll probably also want to have some or all of the artdaq
processes run on hosts different than the host you’re running
DAQInterface on, so you’ll want to change “localhost” accordingly.
Finally, if you decide you want to have partitions in your DAQ, you’ll
want more than one boot file, where each boot file has unique settings
for request_address, request_port, tcp_base_port and also
partition_number if your fragment generators make use of that parameter.

## Configurations

While it’s useful for testing out DAQInterface initially just to use
configurations which exist in directory trees on the local filesystem,
experiments should use artdaq_database to store their configurations.
How to get DAQInterface to search a database instance for configurations
is described <LINK>
