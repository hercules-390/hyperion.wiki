As far as the Open Systems Interconnect (OSI) model is concerned, Hercules device managers support network connections at level 2 (ethernet frames) or level 3 (IP datagrams).

An operating system running under Hercules accesses the network via a System/360 device, of which Hercules supports, with copious redundancy, but all differently:
<ul>
<li>Channel-to-channel adapter.
Hercules supports four device managers for a channel-to-channel adapter for various types of connections.
<dl>
<dt>CTCT</dt><dd>Connect to another CTCT in a different Hercules instance. 
<dt>CTCI<dd>Connect to a host network interface using the original TCP/IP (Wiscnet) stack-to-stack protocol.
<dt>LCS<dd>Connect to a host network interface as a lan control station at the ethernet packet level.
<dt>PPP<dd>Create an MPCPTP type of connection.
</dl>
<li>Lan Control Station.
<li>Queued direct I/O to an ethernet adapter.
</ul>

See also: [z/OS networking](http://pic.dhe.ibm.com/infocenter/zos/v1r12/index.jsp?topic=%2Fcom.ibm.zos.r12.halz002%2Fgatewayfunctions.htm)