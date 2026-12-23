# ATN Exercise 5

---

Author: Suvansh Shukla  
Matriculation No: 256245

---

## 1. BitTorrent

### 1.1

1. On join, when fewer than 4 pieces have been downloaded
2. On handshake | Calculates the set of rarest pieces in the neighborhood and
   downloads the rarest pieces.
3. Download is almost complete, it's harder to get new pieces so you start to
   contact everyone. All peers are requested from all neighbours.

### 1.2

(1) Piece Overlap: (2+2+0+2+2+2)/6 = 10/6 = 1.666
(2) Distributed copies: 0 (3 is missing from every peer)
(3) Set of rarest pieces as seen by A: 1,2,4,5,6
(4) Next piece to be scheduled by A: 4

The 'X' marks which are present in the network and not what's missing!

### 1.3

Since every piece is uniformly distributed, the probability of
getting new piece is:

$p = \frac{n-m}{n}$

The expected number of trials for one successful request is:

$E[total\ requests] = \sum\limits^{n-1}_{m=0}\frac{n}{n-m}$

Taking out "n" it becomes a harmonic equation:

$$
E[total\ requests]=n\left(\frac{1}{n} + \frac{1}{n-1} + \frac{1}{n-2} + ...
+ \frac{1}{2} + \frac{1}{1}\right) = n\sum\limits_{k=1}^{n}\frac{1}{k}=nH_n
$$

Plugging in n=7 and solving, it results in:

$E[total\ requests]=7+3.5+2.333+1.75+1.75+1.4+1.167+1=\frac{363}{20}=18.15$

## 2. WebRTC

### 2.a

Signaling is used for discovery when devices on different networks try to locate
one another. The set-up messages used to negotiate media format is done via Signaling.

WebRTC or Signaling is typically implemented with the help of a go-between. This
is usually a web server (application) that connects two browsers. Sometimes the
web servers (applications) may be different and try to identify each other
first, then connect their clients.

### 2.b

According to [Mozilla][mdn-ice] ICE is:

ICE (Interactive Connectivity Establishment) is a framework used by WebRTC (among
other technologies) for connecting two peers, regardless of network topology
(usually for audio and video chat).

ICE Candidates are, according to [Mozilla][mdn-ice-candidates]:

An ICE candidate describes the protocols and routing needed for WebRTC to be able
to communicate with a remote device. When starting a WebRTC peer connection,
typically a number of candidates are proposed by each end of the connection,
until they mutually agree upon one which describes the connection they decide
will be best. WebRTC then uses that candidate's details to initiate the connection.)

### 2.c

According to [Mozzila][mdn-rtp]:

The Real-time Transport Protocol (RTP) is a network protocol which described how
to transmit various media (audio, video) from one endpoint to another in a
real-time fashion. RTP is suitable for video-streaming application, telephony
over IP like Skype and conference technologies.

The secure version of RTP, SRTP, is used by WebRTC, and uses encryption and
authentication to minimize the risk of denial-of-service attacks and security
breaches.

SRTP mitigates the impact of packet loss by including timestamps, sequence numbers
and payload format. Timestamps help with managing synchronization, sequence numbers
help with packet loss and reordering detection. While, payload format tells the
receiver the encoded format of the data.

Retransmission involves resending packets when loss is detected. This avoids overhead
when sending, but adds delay (round-trip, due to an extra back & forth). Forward
Error Correction involves sending redundant packets beforehand. This avoids the
roundtrip delay but adds extra packets which may lead to congestion.

### 2.d

In WebRTC, group calls use a mesh like architecture. This means that every participant
sends data to every other participant. This makes connections grow very quickly,
each device must hand many streams simultaneously. This increases congestion,
overloads CPU resources and reduce reliability.

These issues may be addressed by having participants receive and forward each other's
streams or by combining streams.

### 2.e

RTCPeerConnection can lead to fingerprinting by leaking local and public IP addresses.
These IPs can become visible to websites that query the API.

ICE gathering is done for finding the viable candidates to make connections with.
Websites misuse this by collecting candidate details such as network addresses
and patterns in WebRTC behavior which can help link visits or reveal a connection
differing by IP address seen by the site.

Countermeasures to these issues can be done by limiting candidate exposures and
by obfuscating local addresses.

### 2.f

New tech like 5G promises faster speeds, this may help reduce latency and improve
real-time performance for different applications like video calls or live streaming.

Edge computing may allow processing of data to happen closer to users thus helping
in the same way by reducing delay and improving speed. This may also have the added
benefit of security as data isn't sent to other countries or remote third party
servers.

## 3. NAT Traversal

### 3.a

ICE or interactive connectivity establishment is a way for two devices to establish
a direct connection across NATs and firewalls by gathering possible network paths
and testing them to find one that works.

STUN is a protocol where two devices send packets to a server to learn the public
IP addresses of each other. This is usually done when both devices are behind NATs.
A STUN server is usually a separately managed third-party entity.

TURN protocol the server acts as a relay meaning both devices only send data and
never actually receive it. Thus all the communication goes over this server, which
may become a bottleneck.

TURN does send AND receive data! Peers don't only send to the TURN server.

### 3.b

According to [cisco][nat-variations]:

The four treatments observed in implementations are:

- Full Cone: A full cone NAT is one where all requests from the same internal
  IP address and port are mapped to the same external IP address and port.
  Furthermore, any external host can send a packet to the internal host, by
  sending a packet to the mapped external address.
- Symmetric: A symmetric NAT is one where all requests from the same internal
  IP address and port, to a specific destination IP address and port, are
  mapped to the same external IP address and port. If the same host sends a
  packet with the same source address and port, but to a different
  destination, a different mapping is used. Furthermore, only the external
  host that receives a packet can send a UDP packet back to the internal host.

With symmetric NATs STUN doesn't work, so media peer-to-peer is not possible.
The challenge in this case is finding a fallback mechanism.

### 3.c

Src: 198.51.100.84:32792
Dst: 203.0.113.40:443

Src: 203.0.113.40:443
Dst: 198.51.100.84:32792

Src: 203.0.113.40:443
Dst: 192.168.0.10:45647

### 3.d

According to [TP-Link][upnp]:

UPnP (Universal Plug and Play) lets devices automatically request open ports
from your router, so they can access the Internet without any manual setup on
your end.

UPnP lets a peer-to-peer app ask your router to open the ports it needs for
incoming connections, avoiding manual port forwarding

### 3.e

| Msg. | From | To | Message/Purpose |
|------|------|----|-----------------|
| 1    | A    | S  | Request Connection to B |
| 2    | B    | S  | Request Connection to A |
| 3    | S    | A  | Respond with B's public endpoint |
| 4    | S    | B  | Respond with A's public endpoint |
| 5    | A    | B  | Direct Peer-to-Peer connection established |

### 3.f

STUN hole-punching can fail when using Symmetric NATs, which assign
different external ports for each destination, making it hard to
establish a direct connection. If STUN fails we can use a TURN to
act as a relay.

---

[mdn-ice]: https://developer.mozilla.org/en-US/docs/Glossary/ICE#:~:text=ICE%20%28Interactive%20Connectivity%20Establishment%29%20is%20a%20framework%20used%20by%20WebRTC%20%28among%20other%20technologies%29%20for%20connecting%20two%20peers%2C%20regardless%20of%20network%20topology%20%28usually%20for%20audio%20and%20video%20chat%29%2E
[mdn-ice-candidates]: https://developer.mozilla.org/en-US/docs/Web/API/RTCIceCandidate#:~:text=An%20ICE,connection,-%2E
[mdn-rtp]: https://developer.mozilla.org/en-US/docs/Glossary/RTP#:~:text=The,SDP%2E
[nat-variations]: https://community.cisco.com/t5/collaboration-knowledge-base/demystifying-nat-traversal-with-stun-turn-and-ice/ta-p/4766853#:~:text=Section%205%C2%A0%3A%20NAT%20Variations
[upnp]: https://www.tp-link.com/us/blog/2531/what-is-upnp-and-should-you-enable-it-on-your-router-/#:~:text=UPnP%20%28Universal%20Plug%20and%20Play%29%20lets%20devices%20automatically%20request%20open%20ports%20from%20your%20router%2C%20so%20they%20can%20access%20the%20Internet%20without%20any%20manual%20setup%20on%20your%20end
