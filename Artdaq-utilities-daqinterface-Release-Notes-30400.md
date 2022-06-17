# Artdaq utilities daqinterface Release Notes 30400

## Introduction

This version of DAQInterface contains cleaner error reporting, and fixes
bugs related to the sending of events from eventbuilders to dispatchers
as well as the terminal DAQInterface was running in freezing up when
typed on.

## Reference

-   DAQInterface instructions:
    https://cdcvs.fnal.gov/redmine/projects/artdaq-utilities/wiki/Artdaq-daqinterface
-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq_utilities_daqinterface/v3_04_00

## *artdaq_utilities_daqinterface* version:“v3_04_00”

### New features:

-   Work done on reducing screen clutter during error reporting
-   If DAQInterface is hung or nonresponsive and doesn’t respond to the
    typical <code>kill_daqinterface_on_partition.sh
    <partition number></code> command, can now add the
    <code>—force</code> option to ensure it’s killed off.

### Bug fixes and Improvements:

-   Issue \#21804: fixed issue where terminal DAQInterface ran in would
    freeze up when input was typed into it
-   Issue \#21856: fixed bookkeeping problem with sending events from
    eventbuilders to dispatchers

### Operational changes:

None.
