https://networkonchip.wordpress.com/2011/02/22/simulators/

Comparision of NoC simulators 

http://www.princeton.edu/~carch/kaisopos/FaultModel/

A Fault Modeling Tool for NoCs 

http://www.eecg.utoronto.ca/~jayar/software/software.html

FPGA CAD Software From the Toronto FPGA Research Group

[http://www.lisnoc.org/](http://www.lisnoc.org/)

LISNoC is a free Network-on-Chip implementation, mainly for academic or teaching purposes, but freely available for any use under the MIT license. It is implemented in Verilog.

It is a straight forward implementation with a strong focus on easiness to understand the code and extendability.

Main features:

* Virtual channel support
* Flexible router configuration (number of input ports, number of output ports,..)
* Wormhole routing, strict ordering
* Round-robin arbitration for link multiplexing

[http://www.opensocfabric.org](http://www.opensocfabric.org)

The OpenSoC Fabric is an ongoing project to create a open source network-on-chip generator capable of creating a synthesizeable network for connecting processors, memory and I/O devices.

[https://nocrouter.codeplex.com/](https://nocrouter.codeplex.com/)

Open source low latency network-on-chip (NoC) router RTL in Verilog for FPGA. The code is optimized for low hardware cost and high operating speed.
We benchmark our work against two other high performance opensource NoC router architecture: 
- CONNECT: http://users.ece.cmu.edu/~mpapamic/connect/
- Stanford NoC: https://nocs.stanford.edu/cgi-bin/trac.cgi/wiki/Resources/Router

Our proposed router outperform CONNECT with 50 % lesser hardware resources usage and works with twice operating frequency when CONNECT is configured as one-clock cycle latency router and compared to two-clock cycle latency works with 35~20 % higher operating frequency. 

[http://nocs.stanford.edu/cgi-bin/trac.cgi/wiki](http://nocs.stanford.edu/cgi-bin/trac.cgi/wiki)

The website of the Network-on-Chip project of the ​Concurrent VLSI Architecture group at ​Stanford University.

http://projects.csail.mit.edu/heracles/index.html

Heracles is a complete multicore system written in Verilog. It is fully parameterized and can be reconfigured and synthesized into different topologies, sizes, and memory configurations.