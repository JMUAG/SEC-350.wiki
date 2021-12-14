Firewall - A device or application that analyzes packet headers and enforces policy based on protocol type, source address, destination address, source port, and/or destination port. Packets that do not match policy are rejected.

Intrusion Detection System - A device or application that analyzes whole packets, both header and payload, looking for known events. When a known event is detected a log message is generated detailing the event.

Intrusion Prevention System - A device or application that analyzes whole packets, both header and payload, looking for known events. When a known event is detected the packet is rejected.
Some devices are now combining all of these functions into a single security device (Smart Firewall, Next Gen Firewall, etc…). Snort can be run in IDS or IPS modes.
An intrusion detection system (IDS) analyzes traﬃc patterns and reacts to anomalous patterns by sending out alerts.

Note that an IDS is inherently reactive; the attack has already begun when the IDS alerts.

Weird.log
Unusual/exceptional activity that can indicate malformed connections, traffic that doesn’t conform to a particular protocol
Context is your judge!

Notice.log
Identifies specific activity that Zeek recognizes as potentially interesting, odd, or bad.

PREFIX/etc/node.cfg
Monitoring Interface

$PREFIX/etc/networks.cfg
Configure the monitored environment

$PREFIX/etc/zeekctl.cfg
Configure the email address to receive messages and a desired log archival frequency

By default, when Zeek sees network traffic using an application protocol it knows about, it will log the details of those transactions to a file with a .log extension

Gives you a mechanism to create custom logic for processing the transactions in the traffic it is examining

Treats the actions taken by a protocol as a series of events, for which you can register event handlers written in Zeek code

Zeek uses: NSM
Intrusion Detection
Network Investigations
Developing Solutions
Research

 types of IDS:
Host Based IDS
Installed locally on machines
Monitoring local user activity
Monitoring execution of system programs
Monitoring local system logs
Network IDS (NIDS)
Sensors are installed at strategic locations on the network
Monitor changes in traffic pattern/ connection requests
Monitor Users’ network activity – Deep Packet inspection
In this lab we’re discussing NIDS

There are two types of errors when considering any intrusion detection system.

False negatives: a genuine attack is not detected. 
False positives: harmless behavior is misclassiﬁed as an attack.

Which do think is a bigger problem?

An intrusion detection system is:
accurate: if it detects all genuine attacks;
precise: if it never reports legitimate behavior as an attack.

It is easy to make an IDS that is either accurate or precise! Why? 
It’s hard to do both simultaneously.

SNORT:
alert: Alerts and logs the packet when triggered.
log: Only logs the packet when triggered.
pass : Ignores or drops the packet or traffic matching.
activate : Alerts then activates a dynamic rule or rules.
dynamic : Ignores, until started by the activate rule, at which time, acts as a log rule.
drop : block and log the packet
reject : block the packet, log it, and then send a TCP reset if the protocol is TCP or an ICMP port unreachable message if the protocol is UDP. 
sdrop : block the packet but do not log it. 

$EXTERNAL_NET is a config value set in snort.conf.  

IP is specified also as dotted notation with CIDR masks. “any” is also valid.

! is the negation operator


Multiple IP specifications can be included using square brackets [ ] and comma-separating. Do not add spaces! 

Port can be specified as:
	any 	-- any port
	1:1024   	-- ports 1 to 1024 inclusive
	55:          	-- ports 55 and higher
	:55  	-- ports 0 to 55 (inclusive)

msg: <sample message>	Logs message into /var/snort/log
flags: <AFPRSU210>	Matches specific TCP flags
content: <text>	Matches specified text in packet
content: |<hexadecimal>|	Matches specified hex chars
sid: <snort ID>	Unique number to identify rules easily. Your rules should use SIDs > 1,000,000
rev: <revision #>	Rule revision number
reference:<ref>	Where to get more info about the rule
gid:<generator ID>	Identifies which part of Snort generated the alert. See /etc/snort/gen-msg.map for values

host-to-host:
Dedicated connection between two hosts can be established using the same technology
Not a common use case but can be done, particularly if you have a service (consider syslog or MySQL transactions) you wish to secure between say an app server and remote database or log server and crypto is not baked in to those protocols.

tsl:Transport Layer Security (TLS)/Secure Sockets Layer (SSL)
Layer 5+ protection
Widely used to protect the data portion of TCP/IP communications
Protects against eavesdropping (confidentiality) and data payload tampering (integrity).
Offers certificate-based protection against spoofing (authentication)

ipsec:Internet Protocol Security
Layer 3 (network layer) protection
Widely used to secure communications on Virtual Private Networks (VPN)
Can protect against eavesdropping, tampering, and spoofing

site-to-site:
Geographically separated organization
Establish a long term connection that makes site-to-site connectivity transparent to end users
When user in Burlington accesses the Montreal Web Server, it is done seamlessly, securely, and transparently, even if running over http
Encryption occurs between two configured gateways, and clients act normally.

