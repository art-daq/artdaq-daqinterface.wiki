# Artdaq utilities daqinterface Release Notes 30702

## Introduction

Eliminate obsolete/unnecessary output; systematized the boot file’s
debug levels so that they mean the following:  
1 — standard  
2 — meant to help an experiment’s users debug problems  
3 — meant to help DAQInterface developers debug problems

## Reference

-   DAQInterface instructions:
    https://cdcvs.fnal.gov/redmine/projects/artdaq-utilities/wiki/Artdaq-daqinterface
-   Downloads:
    https://scisoft.fnal.gov/scisoft/packages/artdaq_daqinterface/v3_07_02

## *artdaq_utilities_daqinterface* version:“v3_07_02”

### New features:

-   Issue \#23364: cleaner, more logical DAQInterface output
-   Issue \#23792: addition of trace_set and trace_get functions allow
    DAQInterface users to control TRACEs in artdaq processes
-   Issue \#23784: DAQInterface has the ability to print its messages to
    MessageViewer if artdaq supports this (see Issue \#21799)
-   Issue \#23725: If a routing-related table appears more than once in
    a FHiCL document, DAQInterface throws an exception

### Bug fixes and Improvements:

Nothing major

### Operational changes:

Nothing major (users can continue behaving as before and they can
continue taking data)
