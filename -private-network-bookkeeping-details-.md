# Private network bookkeeping

By default, DAQInterface will try to modify the values of FHiCL
parameters during bookkeeping so as to take advantage of private
networks which may be available on the hosts on which artdaq processes
exist. There are two primary categories for which this bookkeeping is
performed: use of a routing_master to mediate between boardreaders and
eventbuilders, and the use of data requests sent by eventbuilders up to
boardreaders. Both categories are addressed here:

## Private network bookkeeping for data routing

In a given subsystem, if a routing_master is used, DAQInterface will
alter the FHiCL parameters for the artdaq processes involved in the
routing if the relevant processes all have access to the same private
network.

Here, “relevant processes” includes:

\- The routing_master process itself

\- The boardreaders in its subsystem which send fragments (as opposed to
nonsending boardreaders)  
- Any eventbuilders in a parent subsystem which send data to the
subystem.

To determine if these processes share a private network, DAQInterface
looks to see whether a network of the form 192.168.x.y or 10.a.b.c is
available across all the nodes on which the relevant processes exist,
though to find a match it only looks at the first three of the four
octets of the addresses. If more than one network satisfies the
requirements, DAQInterface picks one at random. It then will set the
value of the “routing_master_hostname” FHiCL parameters for the
processes to the address of the private network node on which the
routing_master exists (e.g., “192.168.157.12”) and set the value of the
“table_update_multicast_interface” FHiCL parameters to the same address
but with the last octet zero’d out (e.g., “192.168.157.0”)

If no private network is found which is shared by the processes, those
two FHiCL parameters will **not** have their values altered, and instead
DAQInterface will print a warning like the following:

    Warning: disable_private_network_bookkeeping isn't set to true in the
    DAQInterface settings file "/home/jcfree/DAQInterface/settings_example" --
    it defaults to false if unset -- but no private network was found visible
    both to the routing process RoutingMaster1 and the all the processes the
    routing process works with (component02, component01)

## Private network bookkeeping for data requests

In a given subystem, if some boardreaders are used such that their
request_mode isn’t set to ignored, then DAQInterface will alter the
FHiCL parameters for artdaq processes involved in the requests. In this
case, the relevant processes are:

-Boardreaders in the subsystem which don’t push fragments, but rather,
expect requests to come in (i.e., have “request_mode” set to window,
buffer or single).  
-Eventbuilders in the subsystem which have “send_requests: true” set

DAQInterface uses the same algorithm to determine if these processes can
see the same private network(s) here as it does in its data routing
bookkeeping; again, if there’s more than one private network available
it’s random which one gets picked. If it finds a private network, it
will set the value of “multicast_interface_ip” across the processes
involved in requests to the private network address, but with the last
octet zero’d out.

If no private network is found which is shared by the processes,
multicast_interface_ip’s value will **not** be altered, and instead
DAQInterface will print a warning like the following:

    Warning: disable_private_network_bookkeeping isn't set to true in the
    DAQInterface settings file "/home/jcfree/DAQInterface/settings_example" --
    it defaults to false if unset -- but no private network was found visible
    to all the processes involved in data requests for subsystem 1:
    component02, EventBuilder1

For historic details on the implementation of this feature, you can look
at Issue \#22226
