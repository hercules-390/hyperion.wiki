An operating system running under Hercules accesses the network via a System/360 device, of which Hercules supports:
* Channel-to-channel adapter.
Hercules supports three device managers for a channel-to-channel adapter for various types of connections, all of which are limited to the IP layer:
CTCT to connect to another CTCT in a different Hercules instance; CTCI to connect to a host network interface using the original TCP/IP stack-to-sack protocol; LCS connects to a host network interface as a lan control station at the ethernet packet level; and PPP creates an MPCPTP type of connection.
* Lan Control Station.
* Queued direct I/O to an ethernet adapter.

See also: [z/OS networking](http://pic.dhe.ibm.com/infocenter/zos/v1r12/index.jsp?topic=%2Fcom.ibm.zos.r12.halz002%2Fgatewayfunctions.htm)