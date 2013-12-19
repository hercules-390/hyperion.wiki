As far as the Open Systems Interconnect (OSI) model is concerned, Hercules device managers support network connections at level 2 (ethernet frames) or level 3 (IP datagrams).

An operating system running under Hercules accesses the network via a System/360 device, of which Hercules supports, with copious redundancy, but all slightly differently:
<ul>
<li>Channel-to-channel adapter.
<p>
The channel-to-channel adapter was an integrated adapter in System/360 and /370;
it has two bus and tag interfaces that connect to the channels of two systems. 
<p>
On ESCON and later, a CTC is imlemented by an optic fibre from one system (channel director) to another; the 
protocol is implemented at the IOCP level.
The fibre has to be installed even for CTCs between LPARs.
<p>
Hercules supports three device managers for a channel-to-channel adapter for various types of connections.
<dl>
<dt>CTCT</dt><dd>Connect to another CTCT in another Hercules instance. 
<dt>CTCI<dd>Connect to a host network interface using the original TCP/IP (Wiscnet) stack-to-stack protocol.
<dt>PPP<dd>Create an MPCPTP type of connection to another instance of the z/OS communications manager.
</dl>
<li>Lan Control Station.
The LAN control station was an outboard (separate box) adapter that usually connected via bus and tag and looked like a channel-to-channel adapter, though integrated LCS was offered for the 9370. 
<dl>
<dt>LCS<dd>Connect to a host network interface as a lan control station at the ethernet packet level.
</dl>
<li>Queued direct I/O to an ethernet adapter.
Queued direct I/O is an IBM proprietary undocumented interface, even the instructions are not documented, though z/Linux shows examples of use.
</ul>

See also: [z/OS networking](http://pic.dhe.ibm.com/infocenter/zos/v1r12/index.jsp?topic=%2Fcom.ibm.zos.r12.halz002%2Fgatewayfunctions.htm)