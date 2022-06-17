# Artdaq utilities daqinterface Release Notes 30500

## Introduction

DAQInterface now accepts the “external_run_control” value of
DAQINTERFACE_PROCESS_MANAGEMENT_METHOD, allowing its develop-branch
version to work on ProtoDUNE and rendering obsolete the
feature/protodune branch

## Reference

-   DAQInterface instructions:
    https://cdcvs.fnal.gov/redmine/projects/artdaq-utilities/wiki/Artdaq-daqinterface
-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq_utilities_daqinterface/v3_05_00

## *artdaq_utilities_daqinterface* version:“v3_05_00”

### New features:

-   Issue \#22137: when DAQINTERFACE_PROCESS_MANAGEMENT_METHOD is set to
    “external_run_control”, DAQInterface works on the ProtoDUNE cluster
    without the need for any special modifications

### Bug fixes and Improvements:

Nothing major

### Operational changes:

Users (in practice ProtoDUNE users) have the option of running
DAQInterface in a mode where a run control is in direct control of the
processes
