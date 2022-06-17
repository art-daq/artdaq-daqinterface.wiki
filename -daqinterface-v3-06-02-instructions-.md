# daqinterface v3 06 02 instructions

# A brief overview

DAQInterface is a set of Python and Bash scripts which make it easy to
start and run an existing artdaq-based DAQ system. Specifically, this
means the ability to select how many of each type of artdaq process
(BoardReaders, EventBuilders, DataLoggers, Dispatchers and
RoutingMasters) to use in a running DAQ system, as well as what hosts
they should run on. Additionally, DAQInterface provides built-in support
for sending transitions via XML-RPC to artdaq processes at the command
line as well as the saving of metadata related to a run (such as the
version of artdaq used, the location of the artdaq logfiles, etc.).

# Getting started

Getting DAQInterface to perform runs takes about 10 minutes, assuming
you already have an installation of the artdaq-demo package which is
based on artdaq v3. If you don’t already have an artdaq-demo
installation, you can just execute the following:

    wget https://cdcvs.fnal.gov/redmine/projects/artdaq-demo/repository/revisions/develop/raw/tools/quick-mrb-start.sh
    chmod +x quick-mrb-start.sh
    ./quick-mrb-start.sh --tag=v3_06_02

For using other artdaq-based packages besides artdaq-demo with
DAQInterface, after reading this wiki take a look at the links at the
bottom of this page. If you’re stuck after reading the documentation,
please contact John Freeman at jcfree@fnal.gov.

If you’re using a ups products directory which doesn’t yet contain
DAQInterface v3_06_02, you can get it from Fermilab’s SciSoft site:

    cd <products directory>  # Replace <products directory> with the actual name of your products directory
    curl -O https://scisoft.fnal.gov/scisoft/packages/artdaq_daqinterface/v3_06_02/artdaq_daqinterface-3.06.02-noarch.tar.bz2
    tar xjf artdaq_daqinterface-3.06.02-noarch.tar.bz2
    rm -f artdaq_daqinterface-3.06.02-noarch.tar.bz2

  
And when you have DAQInterface v3_06_02 in your products directory, you
can set it up:

    source <products directory>/setup   # Replace <products directory> with the actual name of your products directory
    setup artdaq_daqinterface v3_06_02 

Now, let’s create a DAQInterface work area:

    mkdir $HOME/DAQInterface    # You can, of course, make a directory with another name if you like
    cd $HOME/DAQInterface
    cp $ARTDAQ_DAQINTERFACE_DIR/docs/user_sourcefile_example .
    cp $ARTDAQ_DAQINTERFACE_DIR/docs/settings_example .
    cp $ARTDAQ_DAQINTERFACE_DIR/docs/known_boardreaders_list_example .
    cp $ARTDAQ_DAQINTERFACE_DIR/docs/boot.txt .

Since DAQInterface doesn’t know the experiment-specific requirements of
its user, we’ll want to create a file to source which sets up an
environment appropriate for our needs. In our area, this file is
“user_sourcefile_example”. Let’s open it up, and look at the top line:

    export DAQINTERFACE_SETTINGS=$ARTDAQ_DAQINTERFACE_DIR/docs/settings_example

What you’ll want to do is change this top line so that the
DAQINTERFACE_SETTINGS variable refers to fully-qualified filename of the
settings_example file we copied into our area. Once you’ve done that,
let’s open the settings_example file itself, and modify the line

    productsdir_for_bash_scripts: $HOME/path_to_product_dir_not_yet_defined/products

  
so that the value of “productsdir_for_bash_scripts” points to a products
directory which contains xmlrpc_c (for sending messages to
DAQInterface),root (to allow the execution of scripts which crosscheck
the \*.root files output by the DAQ), and fhiclcpp (so DAQInterface can
reformat the FHiCL documents it sends to the artdaq processes). Then
modify the lines

    log_directory: /tmp
    record_directory: $HOME/run_records

  
so they refer to the directories in which you’d like artdaq to output
its logfiles (<code>log_directory</code>) and to save records of what
happened during each run (<code>record_directory</code>). It’s
recommended that you not leave the log directory as “/tmp”, otherwise
your logfiles will most likely be periodically removed. Of course, make
sure the directories you set here actually exist.

The last file we’ll edit is the boot.txt file. This file will be passed
to DAQInterface on the boot transition (i.e., the transition in which
DAQInterface launches the artdaq processes). Take its top line:

    DAQ setup script: name_of_DAQ_setup_script_not_yet_defined

  
…and replace name_of_DAQ_setup_script_not_yet_defined with the
fully-qualified filename of the script you want DAQInterface to source
before it tries to launch artdaq processes. E.g., if you installed
artdaq-demo with the quick-mrb-start.sh script in
$HOME/artdaq-demo-installation, you’d want to replace
“name_of_DAQ_setup_script_not_yet_defined” with
“$HOME/artdaq-demo-installation/setupARTDAQDEMO”.

You’ll also see that hosts (all <code>localhost</code>) have been
defined for two EventBuilders, a DataLogger and a Dispatcher; we’ll
leave them like that for now.

# A first walkthrough

Now that we’ve made the needed modifications to the files in our area,
it’s time to set up the environment for DAQInterface to run. In the
terminal, type

    source <products directory>/setup  # If you didn't do this earlier
    setup artdaq_daqinterface v3_06_02 # " " " " " " 
    export DAQINTERFACE_USER_SOURCEFILE=$PWD/user_sourcefile_example
    source $ARTDAQ_DAQINTERFACE_DIR/source_me

  
…where for the future, you may want to consider putting all those
commands in a single file to source, since you need to do this whenever
you log in and want to use DAQInterface. You’ll see something like the
following:

    * The command was successful
    * To launch, just type "DAQInterface &" (excluding quotes, ampersand optional)
    * Output will be logged in /tmp/daqinterface_jcfree/DAQInterface_partition<N>.log, where <N> 
      is the partition the DAQInterface instance is on
    * Help is available at https://cdcvs.fnal.gov/redmine/projects/artdaq-utilities/wiki/Artdaq-daqinterface

  
so then we type

    DAQInterface &

  
and you’ll see one of two possible outputs. Assuming there isn’t already
a DAQInterface running on the default port DAQInterface listens on,
you’ll see something like the following:

    Mon Jul 29 12:18:54 CDT 2019: DAQInterface in partition 0 launched and now in "stopped" state, listening on port 10000

  
in which case the launch was successful, and you can skip down to the
next paragraph. However, if there IS a DAQInterface already running on
your host, you’ll see:

    There already appears to be a DAQInterface instance running on the requested partition number (0); please either kill the instance (if it's
    yours) or use a different partition. Run "listdaqinterfaces.sh" for more info.

  
where if you run <code>listdaqinterfaces.sh</code> you’ll see something
like:

    DAQInterface instance was launched at 11:08 by jcfree in partition 0 listening on port 10000

  
In your environment, there’s an environment variable called
DAQINTERFACE_PARTITION_NUMBER which is used when DAQInterface is
launched to determine which port to listen on. Partition numbers count
up sequentially from 0, and only one DAQInterface instance can be used
per partition. The default value of DAQINTERFACE_PARTITION_NUMBER is 0;
if there’s already a DAQInterface instance running on this partition,
your options are (1) to launch DAQInterface on an unused partition, or
(2) to kill the DAQInterface instance using partition 0, assuming it’s
controlled by your user account and you know it’s not in active use. To
launch DAQInterface in an unused partition, you could just do the
following, e.g.:

    export DAQINTERFACE_PARTITION_NUMBER=1
    DAQInterface &

  
and to kill the existing DAQInterface on partition 0 and launch your new
one, you could do

    kill_daqinterface_on_partition.sh 0
    DAQInterface &

…where if the kill_daqinterface_on_partition.sh command appears to hang,
hit Ctrl-c and run it again with the option “—force” added. DAQInterface
is now ready to receive transition commands. Now type the following:

    just_do_it.sh ./boot.txt 0 --config "demo" --comps "component01 component02"

  
This command can be understood to mean, “Give DAQInterface the file
./boot.txt which tells it how many artdaq processes to launch and where
to launch them, initialize the processes after they’re launched with the
FHiCL documents found in the configuration called demo, and in
particular, initialize two BoardReaders with FHiCL documents called
component01.fcl and component02.fcl”. After executing the command, give
it a few moments, and you should eventually see something like the
following:

    Mon Sep 18 14:29:13 CDT 2017: START transition complete for run 959
    Will acquire data until Ctrl-C is hit

  
DAQInterface is now in the “running” state. We’ll step through the
commands executed automatically by the script in a moment, but
essentially what we’ve done is launched a system running two
ToySimulator fragment generators in two BoardReader processes, where
events are assembled by two EventBuilders and sent to a DataLogger which
saves them to disk and sends them to a Dispatcher. To stop datataking,
hit <code>Ctrl-c</code> from the terminal running
<code>just_do_it.sh</code>. Momentarily, you should return to the
command line, and in the terminal running DAQInterface, you may need to
scroll up a bit but you should see something like:

    Wed Dec 12 17:24:50 CST 2018: TERMINATE transition complete
    Process manager logfiles (if applicable): mu2edaq01.fnal.gov:~/daqlogs/pmt/pmt-1740.1-20181212172243.log

# A second walkthrough

Whereas <code>just_do_it.sh</code> strung multiple transitions together
in order to make life simpler for the user, for educational purposes
it’s useful to step through running DAQInterface one transition at a
time. In this section, we’ll do just that, as well as provide a fuller
explanation for the output produced during a run. While not required,
you may want to execute the commands from another terminal as it makes
the interface a bit cleaner; in order to do this, open a second
terminal, cd into the “DAQInterface” working directory you created
earlier, and do the following:

    cd $HOME/DAQInterface   # Or whatever your DAQInterface working directory is
    source <products directory>/setup
    setup artdaq_daqinterface v3_06_02
    export DAQINTERFACE_USER_SOURCEFILE=$PWD/user_sourcefile_example
    source $ARTDAQ_DAQINTERFACE_DIR/source_me

  
…assuming you haven’t put the last three commands in a source-able file
as recommended in the previous section. Now that you’ve set up the
environment, assuming you launched DAQInterface in partition 0, run the
following:

    status.sh

  
or, if you launched it in another partition, you’ll want to set the
DAQINTERFACE_PARTITION_NUMBER environment variable accordingly as well.
E.g., if you launched DAQInterface on partition 1, you’d want to do:

     
    export DAQINTERFACE_PARTITION_NUMBER=1 
    status.sh 

  
Either way, you should see this:

    Result:

    String: 'stopped'

  
Essentially, <code>status.sh</code> queries the DAQInterface state
machine and prints DAQInterface’s state to the screen.
<code>just_do_it.sh</code> uses this script to ensure that the
transitions it sends DAQInterface went through successfully. We’re now
in the “stopped” state of DAQInterface - this is the ground state, and
means that no artdaq processes exist. In order to launch processes, we
send the “boot” transition. To send individual transitions, we use the
<code>send_transition.sh</code> script. However, before we boot the
system, we need to specify which components (fragment generators) we
want to use. The allowed fragment generators will be listed by
DAQInterface if you issue it the following command:

    listdaqcomps.sh

  
where the output, *in the terminal in which DAQInterface was launched*,
will look something like this:

    # of components found in listdaqcomps call: 30
    component01 (runs on localhost)
    component02 (runs on localhost)

  
..etc. These lines refer to ToySimulator instances designed to run on
the current host; in a real experiment you’d expect a more complex
listing. They are defined in the file referred to by the
DAQINTERFACE_KNOWN_BOARDREADERS_LIST environment variable; in our car
this is <code>known_boardreaders_list_example</code>. Let’s select two
components (although we could run with just one, or all of them, if we
wanted):

    setdaqcomps.sh component01 component02

  
…at the end of the output when you execute this is “Result: Nil”; this
is expected, and occurs whenever you send DAQInterface this command, or
any of the upcoming transitions. Now we can send the boot transition:

    send_transition.sh boot boot.txt

  
In the terminal running DAQInterface, you’ll see something like this:

    Fri Mar  8 11:06:59 CST 2019: BOOT transition underway

    On randomly selected node (localhost), checking that the setup file ~/artdaq-demo_subrunrollover_fix/setupARTDAQDEMO doesn't return a nonzero value when sourced...done (2.4 seconds).
    Launching the artdaq processes
    Checking that processes are up (check 1 of a max of 5)...found 0 of 6 processes.
    Checking that processes are up (check 2 of a max of 5)...found 6 of 6 processes.
    All processes appear to be up

    artdaq_mfextensions v1_03_03, e15:prof:s64, appears to be available; if
    windowing is supported on your host you should see the messageviewer
    window pop up momentarily

    Determining logfiles associated with the artdaq processes...done (0.0 seconds).

    Fri Mar  8 11:07:17 CST 2019: BOOT transition complete

  
If you’re sending transitions in the same terminal as DAQInterface is
running, hit Enter to return to the command line. The boot.txt file
which you edited earlier is used by DAQInterface during the boot
transition to determine where to find the script to source before it
tries to launch the processes, and then how many EventBuilder,
DataLogger and Dispatcher processes to launch and where to launch them.
The BoardReader processes which get launched are defined when
<code>setdaqcomps.sh</code> is called, combined with the information
provided by <code>known_boardreaders_list_example</code>. What the above
output tells us is that DAQInterface has successfully sourced the DAQ
setup script on one of the nodes it’ll use during the run, that it’s
successfully launched the artdaq processes, and that since the version
of artdaq_mfextensions needed by the MessageViewer application is
available, assuming your terminal’s display settings are set correctly,
a window will pop up which will print messages sent by the artdaq
processes. Finally, it determines the names each artdaq process’s
logfile; this information will be saved later by DAQInterface.

Now that the processes are alive, we’ll configure them with FHiCL
documents. Simply execute the following:

    send_transition.sh config demo

“demo” is the name of the configuration which defines the FHiCL
documents used to initialize the artdaq processes. Technically speaking,
it refers to the subdirectory which can be found in the
<code>$ARTDAQ_DAQINTERFACE_DIR/simple_test_config</code> directory, and
which contains the needed FHiCL documents. Note that you can have
multiple arguments to config, each argument being the name of a
different subdirectory; in this case each argument is referred to as a
“subconfiguration”, and by convention the name of the configuration is
the set of subconfigurations listed alphabetically separated from one
another by a space. If you use subconfigurations, the filenames must be
unique across all subconfigurations; e.g., if you use a subconfiguration
called “eventbuilders” and a subconfiguration called “dataloggers”, you
can’t have a file called metrics.fcl appear in each subconfiguration-
otherwise DAQInterface will throw an exception. It’s possible to change
the way DAQInterface interprets a (sub)configuration name by editing the
user source file, either by switching it to look at another directory on
the filesystem or getting it to use an instance of artdaq-database,
discussed in the advanced links at the bottom of this wiki. If you wish
to see the list of available configurations, just type

    listconfigs.sh

  
and you’ll see something like the following:

    Available configurations: 
    ascii_simulator_example
    combined_eb_and_dl
    config_includes
    demo
    demo_largesystem
    eventbuilder_diskwriting
    file_closing_example
    mediumsystem_with_routing_master
    multiple_art_processes_example
    multiple_dataloggers
    request_based_dataflow_example
    routing_master_example
    simple_subsystems
    subconfigs
    subrun_example

    See file "/tmp/listconfigs_jcfree.txt" for saved record of the above configurations

    Please note that for the time being, the optional
    max_configurations_to_list variable which may be set in
    ~/scratch/DAQInterface_for_updated_documentation/settings_example
    is only applicable when working with the database

  
Most of these configurations are intended for developer use; we’ll be
working with “demo”. Scrolling back up to see the end of the output from
the config transition you’ve sent, you’ll see the return values of the
individual artdaq processes (should be “Success”) and then something
like this:

    Process manager logfiles (if applicable):
    mu2edaq01.fnal.gov:/tmp/DAQInterface_test_instructions2/logs/pmt/pmt-16799.1-20190204161839.log

    Mon Feb  4 16:19:18 CST 2019: CONFIG transition complete

Basically, as a courtesy to users - a particularly useful one, if
MessageViewer isn’t available - the name of the global (i.e., not
per-process) logfile for the run is provided, if available. “If
available” applies because it’s possible to change the method by which
DAQInterface launches processes via the
DAQINTERFACE_PROCESS_MANAGEMENT_METHOD environment variable (details at
the bottom of the wiki), and not all methods support a single logfile.
It’s possible to watch the logfile update in real time if, in a separate
terminal, you type <code>tail -f <name of logfile></code>.

Along with the new logfiles, you’ll also find in the “/tmp” directory a
directory called “run_record_attempted\_<USER>/<DATE>”, where “<USER>”
is your username stored in the environment variable $USER, and <DATE> is
the moment the directory of the same name was created. In here, what
you’ll find are the following:

-The FHiCL documents which are used to initialize the artdaq processes
during the config transition  
-The DAQInterface boot file, boot.txt  
-The metadata file, metadata.txt  
-A copy of the script which DAQInterface sourced before launching the
artdaq processes, setup.txt  
-The list of possible boardreaders DAQInterface used,
known_boardreaders_list.txt  
-The list of process ranks, ranks.txt. This contains relatively
low-level information about the artdaq processes which were actually
used in the run, including the host they ran on, the port they listened
for commands on, and their “rank”. Some diagnostic messages artdaq
produces refer to a process’s “rank”, and this list will translate a
rank to the actual process in question.  
-The settings file used when DAQInterface was launched, settings.txt

If something goes wrong during configuration, the contents of
<code>/tmp/run_record_attempted\_<USER>/<DATE></code> can potentially be
useful for diagnostic purposes. Otherwise, its contents get moved to the
run records directory on the start transition, covered next. Click on
“Show” for details on the metadata file:

{{collapse()  
The metadata file which gets saved in the run records directory (defined
in the settings file as described earlier in this wiki) is formatted
like the following example. The meaning of parameters will be explained
below:

    Config name: demo
    Component #0: component01
    Component #1: component02
    DAQInterface directory: ~/DAQInterface

    # Two possible sets of fields provided below for code info, depending on if a git repo was available: 
    # <git commit hash> <LoCs added on top of commit> <LoCs removed on top of commit> <git commit comment> <git commit time> <git branch> <BuildInfo build time (if available)> <BuildInfo version (if available)>
    # <package version> <BuildInfo build time (if available)> <BuildInfo version (if available)>

    DAQInterface commit/version: cee2c54bbd3d19e8f3e8f5630cc7a3830cd2788a 5 8 "JCF: get just_repeat_run.sh to recognize changes n..." "Thu Jul 25 10:56:49 2019 -0500" "develop" "time from BuildInfo undetermined" "version from BuildInfo undetermined"

    artdaq commit/version: c3b11ea0d96817db2df9ecb187a6d27351600d6b 0 0 "Add artdaq-utilities BuildInfo to ArtdaqBuildInfo_..." "Tue Jul 23 14:16:10 2019 -0500" "feature/22958_artdaq-utilities_BuildInfo" "24-Jul-2019 21:21:48 UTC" "v3_05_00-124-gc3b11ea0"

    artdaq-core-demo commit/version: 3a6ee952b2c4cb2b4f021d87ee1c32b3ffb55937 0 0 "Include the artdaq-core_Utilities library in the O..." "Wed Jun 12 12:47:50 2019 -0500" "develop" "24-Jul-2019 21:21:52 UTC" "v1_06_14-3-g3a6ee95"

    artdaq-demo commit/version: 0795dc06816edf1479765fa708eba7c91e5d603a 0 0 "Add artdaq-utilities BuildInfo to ArtdaqDemoBuildI..." "Tue Jul 23 14:16:32 2019 -0500" "feature/22958_artdaq-utilities_BuildInfo" "24-Jul-2019 21:21:57 UTC" "v3_05_00-24-g0795dc0"

    artdaq-utilities commit/version: 9c0b764ecb339e62f09187891580503d5ed99cfe 0 0 "Merge branch develop into feature/issue22958_add_b..." "Tue Jul 23 13:08:13 2019 -0500" "develop" "time from BuildInfo undetermined" "version from BuildInfo undetermined"


    process management method: pmt


    process manager logfiles: 
    cluck.fnal.gov:/tmp/pmt/pmt-48233.1-20190725125159.log

    boardreader logfiles: 
    cluck.fnal.gov:/tmp/component02-cluck-10100/component02-cluck-10100-20190725125200-48497.log
    cluck.fnal.gov:/tmp/component01-cluck-10101/component01-cluck-10101-20190725125200-48502.log

    eventbuilder logfiles: 
    cluck.fnal.gov:/tmp/EventBuilder1-cluck-10102/EventBuilder1-cluck-10102-20190725125200-48503.log
    cluck.fnal.gov:/tmp/EventBuilder2-cluck-10103/EventBuilder2-cluck-10103-20190725125200-48499.log

    datalogger logfiles: 
    cluck.fnal.gov:/tmp/DataLogger1-cluck-10104/DataLogger1-cluck-10104-20190725125200-48504.log

    dispatcher logfiles: 
    cluck.fnal.gov:/tmp/Dispatcher1-cluck-10105/Dispatcher1-cluck-10105-20190725125200-48505.log

    routingmaster logfiles: 

-   <code>Config name</code>: This is the name of the configuration
    which got passed during the config transition
-   <code>Component \#<N></code>: The Nth component (BoardReader w/
    fragment generator defined) selected for the run
-   <code>process management method</code>: The technique DAQInterface
    used to launch/kill artdaq processes. Defined by the
    $DAQINTERFACE_PROCESS_MANAGEMENT_METHOD environment variable before
    DAQInterface is launched (defaults to pmt).
-   <code>process manager log files</code>: If the pmt technique is used
    to launch and kill processes, the logfile which captures all the
    stdout and stderr of artdaq processes is provided here. If the
    direct technique is used, this will be empty. When available, this
    is the file typically of greatest interest for users (as opposed to
    developers).
-   <code><proctype> logfiles</code>: The names of every individual
    process type’s output logfile (one per process), each one prefaced
    by the host the process in question ran on.
-   <code><packagename> commit/version</code>:
    -   If the package’s git repo was available: its git commit hash,
        lines of code added on top of the commit, lines of code removed
        on top of the commit, the beginning of the git commit comment,
        the git commit time (in timezone the commit was made), and then
        the time (UTC) and version of the build from the package’s
        BuildInfo module (if available)
    -   If the package’s git repo wasn’t available: the version of the
        package used as found in ups, and then the time (UTC) and
        version of the build from the package’s BuildInfo module (if
        available)  
        Packages which get listed in this metadata file can be selected
        in the settings file, referred to by the environment variable
        $DAQINTERFACE_SETTINGS.

The above variables are the ones which appear in the metadata file
during the config transition. However, other variables related to the
actual running will appear as you go through the start and stop
transitions described below; by the time the metadata file has been
finished being written to, something like the following will have been
added:


    DAQInterface start time: Thu Jul 25 17:52:50 UTC 2019

    DAQInterface stop time: Thu Jul 25 17:53:06 UTC 2019

}}

Now let’s issue the start transition:

    send_transition.sh start

  
and then DAQInterface will report

    Wed Dec 21 16:22:29 CST 2016: START transition complete for run 2

Now we’re in the “running” state, as you can confirm if you issue the
<code>status.sh </code> command. Note that the run \# is deduced from
the run records directory - it’s a value one higher than the most
recently saved run in the run records directory. If you look in the run
records directory you’ll now see that the contents of
<code>/tmp/run_record_attempted\_<USER>/<DATE></code> have been copied
into the subdirectory called “2/”, or whatever the number of the run you
just started is.

Stopping datataking and putting DAQInterface in the “ready” state is
quite simple:

    send_transition.sh stop

  
at which point, you can either start a new run, or you can send the
artdaq processes the “shutdown” command and then kill them, via the
terminate transition:

    send_transition.sh terminate

  
You can confirm that you’ve created a \*.root file from the run by
looking in the <code>/tmp</code> directory.

If you wish to repeat a run you’ve already taken without needing to
worry about remembering which configuration you used, which
boardreaders, etc., you can use the just_repeat_run.sh script, like
follows:

    just_repeat_run.sh <run number> 0 

  
which will use the same boot file, the same configuration and the same
boardreaders as were used during the run referred to by
<code><run number></code>. Be aware that if there’s a mismatch between
the code used during <run number> (as determined by the info found in
the metadata.txt file for <code><run number></code> and the code which
currently exists in the installation referred to by <code>DAQ setup
script</code> in the boot file (e.g., commits were made since
<code><run number></code> was performed), then just_repeat_run.sh will
refuse to proceed; you can override this behavior by passing it the
<code>—nostrict</code> argument.

# DAQInterface for your experiment

If you’ve reached this point in the documentation, you’re now ready to
prepare DAQInterface to work not with artdaq-demo, but with your own
experiment’s artdaq-based software. You’ll want to make copies of the
settings file and boot file you’ve been working with and make the
appropriate edits; how to do so is described in
[[daqinterface_v3_06_02_settings_file_reference\|The settings file
reference]] and [[daqinterface_v3_06_02_boot_file_reference\|The
boot file reference]]. You’ll also want to switch to using the
artdaq-database as the source of your configurations rather than the
local directory in the DAQInterface package; making this switch is
described in
[[daqinterface_v3_06_02_changing_the_source_of_the_configurations\|Changing
the source of the configurations]]. DAQInterface has a default set of
rules as to when to automatically end a run if an artdaq process dies or
enters the Error state; to override this set of rules, take a look at
[[daqinterface_v3_06_02_defining_which_processes_are_critical_to_a\_run\|Defining
which processes are critical to a run]].

If you wish to use multiple subsystems in your experiment, the way to
inform DAQInterface is described [[Daqinterface subsystem instructions
\| here]].

To change the underlying method by which DAQInterface launches
processes, set the DAQINTERFACE_PROCESS_MANAGEMENT_METHOD variable
accordingly to one of the following values:

-   **pmt** means DAQInterface uses the artdaq_mpich_plugin package’s
    pmt.rb script to launch processes. This is the default value.
-   **direct** means DAQInterface directly launches the “boardreader”,
    “eventbuilder”, etc. executables from the artdaq package.
    Practically speaking, the difference between this approach and “pmt”
    is that with “pmt”, if an artdaq process dies when DAQInterface is
    in the “running” state it ends the run, while with “direct”, you
    have the option of not letting this happen (click on “Defining which
    processes are critical to a run” a few lines up). Additionally, a
    feature of pmt.rb is that the output of all the artdaq process is
    collected in a convenient single log file; this feature is not
    available in “direct” mode, so each artdaq process’s individual
    logfile must be examined.
-   **external_run_control** means DAQInterface doesn’t launch or
    control processes at all, but instead defers that behavior to some
    other entity. Currently this option is used by ProtoDUNE. Using it
    correctly requires providing DAQInterface with information it
    doesn’t typically need; for details contact John Freeman at
    jcfree@fnal.gov.

Finally, when you call the setdaqcomps.sh command, DAQInterface will
look in the file referred to by the DAQINTERFACE_KNOWN_BOARDREADERS_LIST
environment variable and use the file’s contents to determine the host
and (optionally) the port on which to launch the BoardReaders; the
corresponding information for the other artdaq process types is provided
in the boot file. You’ll want to make a copy of the
$DAQINTERFACE_KNOWN_BOARDREADERS_LIST file we’ve been using, and edit
it, since you’ll want to give your experiment’s fragment generators more
descriptive names than “component01”, “component02”, etc. E.g. if you
want to use the name tpcreceiver02, then you’ll want to both make sure
that a file called tpcreceiver02_hw_cfg.fcl exists in the configuration
you use, and also that there’s a corresponding row in the file
$DAQINTERFACE_KNOWN_BOARDREADERS_LIST which looks like this:

    tpcreceiver02  madeuphost.fnal.gov

  
where of course you’ll want to use a host which is appropriate for your
purposes. Also make sure to edit the user_sourcefile_example to set
DAQINTERFACE_KNOWN_BOARDREADERS_LIST correctly.

At this point in the manual, you’ve learned about many environment
variables used to control DAQInterface. While you’re encouraged to
bookmark this manual in your browser and refer back to it as needed, for
a quick refresher as to what the most important environment variables
are and what they do, just type

    DAQInterface --help

  
at the command line.

# Examining your output

## Assuming all the transitions went off without a problem

The DAQInterface package provides a couple of convenient tools for
rapidly examining the results of your run after it’s complete. As
described earlier, the run records directory provides a great deal of
information on the details of the run, but to look for more detail the
following scripts can be used.

If your run <run number> was performed with
DAQINTERFACE_PROCESS_MANAGEMENT_METHOD set to “pmt”, then since all the
artdaq process’s output gets sent to a single file, you can run this
command:

    show_logfile_for_run.sh <run number> <open file (0 or 1)>

  
…will show the logfile for the run number given in the first argument,
and will open the file for you (or not) depending on whether the second
argument is 1 or 0.

To look at the logfile for a specific artdaq process in your run, you
can do the following:

    show_logfile_for_process.sh <run number> <process label - e.g., "component01" or "EventBuilder1"> <open file (0 or 1)>

For troubleshooting, you can also do

    show_warnings_for_run.sh <run number>

  
…will show all MessageFacility messages of severity level Warning or
Error in the logfile - with the caveat that some warning messages issued
by artdaq processes appear in every run, are considered background
noise, and as such don’t get output by this script, even though they can
still be found in the logfiles.

If you’re using DAQInterface v3_06_02 or later, you can also get a
summary of the data produced during the run:

    show_rootfiles_for_run.sh <run number> (optional integer describing the number of events from each root file you want to see)

  
…which will print out the \*.root files written by every data writing
process across all nodes in your run. An optional second argument is the
number of events from each file to examine; note that this only works if
you either (A) have a rawEventDump alias similar to what’s found in
artdaq-demo in your DAQ setup script, or (B) something in your shell
called rawEventDump which takes the same arguments as setupARTDAQDEMO’s
rawEventDump (i.e., the name of a root file, and optionally an “-n
<number of events to examine>”.

## If there was a failure during the config transition

In this case, the scripts described above won’t work since “run number”
isn’t a meaningful concept in this case - you weren’t able to begin the
run at all, and there’s nothing in the run records directory. However,
DAQInterface does save a temporary directory which contains the files
that *would have been* placed in the run record had the run began; those
files can be found in this area:
/tmp/run_record_attempted\_<your username>/<the partition number you were working on>.

## If there was a failure during the boot transition

This case is the trickiest to debug, since an artdaq process which
doesn’t launch doesn’t have a logfile. You’ll see something like this on
the screen, though you may need to scroll up a bit to see it:

    The following desired artdaq processes failed to launch:

  
…followed by the list of processes which didn’t launch. Often it’s the
case that all the processes associated with a certain node are listed,
perhaps because of a networking issue (firewall, etc.) One or two things
to try: (1) if you’re running with
DAQINTERFACE_PROCESS_MANAGEMENT_METHOD=“direct”, on the node(s) where
processes failed to launch, take a look at
/tmp/launch_attempt\_<your username>\_partition<partition you were working on>;
this file will contain both stdout and stderr from all artdaq processes
on the node. (2) trying to boot again, but setting the “debug level” in
the boot file to “4”, its most verbose level.
