# ATN Exercise 4

---

Author: Suvansh Shukla  
Matriculation No: 256245

---

## Q 1 Video Streaming

### Q 1.1

A buffer is required in video streaming because of the following reasons:

1. Handling jitters: collect frames before hand to prevent sudden jerking
forward/backward while streaming video
2. Handle bandwidth issues: having a buffer when users don't have sufficient
bandwidth helps maintain smooth playback.

### Q 1.2

If a buffer is too small the user may face the following issues during playback:

1. Skip frames: due to bandwidth issues, where one client has more/less
 bandwidth frames may be skipped in transmission.
2. Reduced video resolution: the buffer may simply not store enough pixels to
support high video quality
3. Pausing: if the buffer is too small the playback may constantly catch up to
the buffer and pause out of nowhere.

### Q 1.3

The following are some alternatives to multicast:

1. IP Unicast:

    - Point-to-point communication
    - Not as efficient, as there would be high bandwidth requirements

2. IP Broadcast:

    - Point-to-multipoint transmission
    - Basically flood the network with data, one sender multiple receivers
    - Most efficient in the case of 1 sender & multiple receivers

3. IP Multicast:

    - Multipoint-to-multipoint transmission
    - Efficient for managed networks

### Q 1.4

Among the two approaches of single and multi-tree streaming, single-tree streaming
would be better suited for a scenario with very heterogeneous clients, due to the
following reasons:

1. The single-tree streaming architecture supports a very unfair split of resources
this means having only a few nodes upload constantly with most just downloading would
actually work in support of the design.
2. Due to the mono-directional nature of data flow in this architecture, the nodes
with less upload bandwidth could be kept further from the root anyway thus not disturbing
stability.

### Q 1.5

If the number of clubs is configured to be higher than the number of clients in the system
in BitTorrent Live overlay, the following could happen:

1. A new peer may end up joining a group which is empty
2. There may be data scarcity or missing data issues in the network as each club should technically
carry different chunks.
3. Content distribution may fail as some club members may not be properly connected to other club members

## Q 2 Scalable Video Coding (SVC)

### Q 2.1

Since in the question it is given that in conflict P1 prefers high spatial resolution over others.
In this order: Spatial > Quality > Temporal, P1 would want SVC from HD. Since HD can only be received
from P2, but we see that calculating the required bandwidth (including dependency layers) is greater
than the available bandwidth for P2. This means we must select the next best Spatial resolution, i.e. SD.
SD is available from P5 & P6. Calculating the max SVC that can be supported under bandwidth constraints we
see that P5's "SD Q1 15Hz" and P6's "SD Q0 30Hz" would be likely candidates.

However, keeping our order of preference in mind, we see that P5's "SD Q1 15Hz" is preferred over P6's
"SD Q0 30Hz" as Q1 > Q2.

### Q 2.2

The required elements that have to be requested by P1 from P5 are:
- SD Q0 15Hz (2)
- CIF Q0 15Hz (1) from peer 3
- SD Q1 15Hz (4) from peer 3
- CIF Q1 15Hz (2)

Total bandwidth required for streaming these to P1: 2 + 1 + 4 + 2 = 9kbps

### Q2.3

Given that the available bandwidth of P1 changes to 25kbps, nothing would change.
This is because the maximum SVC quality P1 can achieve remains the same, i.e. "SD Q1 15Hz".
Because, the maximum SVC quality remains the same, the consumed bandwidth is also the same,
i.e. 9Kbps. Hence P1 would continue to receive the same SVC quality even if its bandwidth
changes.
