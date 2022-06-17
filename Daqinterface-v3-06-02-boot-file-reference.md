# Daqinterface v3 06 02 boot file reference

*To return to the main DAQInterface wiki, click on [[
daqinterface_v3_06_02_instructions \|Daqinterface instructions]]*

As you’ve already seen, whenever you send the boot transition to
DAQInterface, you provide as an argument the name of an ASCII file which
contains various parameters. The most important of these parameters is
the name of the script DAQInterface will source before attempting to
launch artdaq processes but there are other parameters which will also
be described here. Look at the boot.txt file from before when we made
our edits (<code>less $ARTDAQ_DAQINTERFACE_DIR/docs/boot.txt</code>);
note that here I’ve left out most commented-out lines:


    DAQ setup script: name_of_DAQ_setup_script_not_yet_defined

    PMT host: localhost

    # debug level can range from 0 to 3 (increasing order of verbosity)
    debug level: 1

    EventBuilder host: localhost
    EventBuilder label: EventBuilder1

    EventBuilder host: localhost
    EventBuilder label: EventBuilder2

    DataLogger host: localhost
    DataLogger label: DataLogger1

    Dispatcher host: localhost
    Dispatcher label: Dispatcher1

These parameters mean the following:

-   <code>DAQ setup script</code>: The fully-qualified name of a script
    which, when sourced, will allow DAQInterface to use the pmt.rb
    command found in artdaq_mpich_plugin to launch artdaq processes (if
    $DAQINTERFACE_PROCESS_MANAGEMENT_METHOD is set as “pmt”) or will
    allow DAQInterface to directly launch the artdaq processes (if
    $DAQINTERFACE_PROCESS_MANAGEMENT_METHOD is set as “direct”).
-   <code>PMT host</code>: If $DAQINTERFACE_PROCESS_MANAGEMENT_METHOD is
    set as “pmt”, this defines the host of artdaq-mpich-plugin’s Process
    Management Tool, in charge of the individual artdaq processes. Note
    that this should not be changed to anything different than
    “localhost”. If $DAQINTERFACE_PROCESS_MANAGEMENT_METHOD is set as
    “direct”, this parameter is meaningless and gets ignored.
-   <code>debug level</code>: A verbosity level for DAQInterface- the
    higher, the more info gets sent to screen. 1 is standard, 4 is the
    highest. 0 not recommended.
-   <code><proctype> host/label</code>: On two lines, the host of an
    instance of the named artdaq process, as well as the stub (“label”)
    of the name of the FHiCL document which will sent to that process
    during the configure transition. Each pair of lines defines a new
    process - e.g., in the example above, we’ve specified two
    EventBuilders, a DataLogger and a Dispatcher. In the case of the
    DataLogger, e.g., it will run on the same host as DAQInterface, and
    during the configure transition, DAQInterface will look in the named
    configuration (e.g., “demo”) for a FHiCL file called
    <code>DataLogger1.fcl</code> whose contents it will send to the
    DataLogger. Not shown in the above boot file example is a
    RoutingMaster process; note that if you add one, you can add *only*
    one, otherwise DAQInterface will throw an exception.

There are also optional parameters which can be set; most of these are
designed to make it easy to partition a DAQ, i.e., run two independent
DAQInterface sessions simultaneously, without causing port collisions,
etc:

-   <code>EventBuilder port</code>and also <code>DataLogger port</code>
    and <code>Dispatcher port</code>. Basically, DAQInterface will
    assign the XML-RPC ports that artdaq processes listen for commands
    on, determining their values as a function of the partition its on.
    However, one can override these defaults by adding a line describing
    the desired port, e.g.
        EventBuilder host: localhost
        EventBuilder label: EventBuilder1
        EventBuilder port: 9999
-   <code>PMT port</code> Similar to the artdaq process ports, but for
    the Process Management Tool. Again, only meaningful if we have
    $DAQINTERFACE_PROCESS_MANAGEMENT_METHOD set to “pmt”
-   <code>request_address</code>: DAQInterface overrides the parameter
    of the same name found in FHiCL documents. You’d find this parameter
    in FHiCL documents written to configure BoardReaders to run in
    window request mode; it’s the address used for EventBuilders to send
    the requests up to BoardReaders. If you don’t set this parameter
    then DAQInterface will default override the parameter with the value
    227.128.<partition number>.129
-   <code>request_port</code>: Similar to <code>request_address</code>,
    but the port, rather than the address, which is used for
    EventBuilders to send requests to BoardReaders. Unlike
    <code>request_address</code>, there’s no default override.
-   <code>table_update_address</code>: Similar to
    <code>request_address</code>, except that (A) it concerns use of the
    RoutingMaster, and (B) it has a default override value of
    227.129.<partition number>.129
-   <code>routing_base_port</code>: Used to override the
    <code>routing_token_port</code> (note the different name) parameter
    found in FHiCL documents, also related to routing. Note that if this
    override is used, then the other routing-related FHiCL parameters
    <code>table_update_port</code> and
    <code>table_acknowledge_port</code> get automatically overridden
    with values 10 and 20 greater than <code>routing_base_port</code>,
    respectively.
-   <code>disable recovery</code>: If set to true, then if some failure
    occurs (e.g., a fragment generator throwing an exception, or a
    process dying), then DAQInterface will not attempt to stop the
    processes, or kill them - it will leave things as untouched as
    possible. The advantage of this is that it’s easier to debug an
    issue if all processes aren’t killed off; the disadvantage is that
    you’ll need to manually kill them off later on.
-   <code>manage processes</code>: Defaulting to <code>true</code>, if
    set to false, DAQInterface will not launch the artdaq processes with
    pmt.rb, nor will it send them transitions - this is left up to the
    experiment to do. Note that the decision to set this to false should
    NOT be taken lightly, as many of the features of DAQInterface (e.g.,
    the ability for it to determine where the logfiles are, saving them
    in the metadata, printing the warnings it finds in them, etc.) will
    be lost.

Finally, if you wish to use different subsystems in your DAQ - described
essentially as a “feature of artdaq which allows different parts of
detector data to be incorporated into the data stream at different
times” on the artdaq wiki at
https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Subsystems - click
[[Daqinterface develop subsystem instructions \| here]].
