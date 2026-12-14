# ATN Exercise 5

---

Author: Suvansh Shukla  
Matriculation No: 256245

---

## 1. BitTorrent

### 1.1

1. On join
2. On handshake | Calculates the set of rarest pieces in the neighborhood and downloads the rarest pieces.
3. Download is almost complete, it's harder to get new pieces so you start to contact everyone

### 1.2

(1) Piece Overlap: (2+2+0+2+2+2)/6 = 10/6 = 1.666
(2) Distributed copies: 0 (3 is missing from every peer)
(3) Set of rarest pieces as seen by A: 1,2,4,5,6
(4) Next piece to be scheduled by A: 4

### 1.3

Since every piece is uniformly distributed, the probability of
getting new piece is:

$p = \frac{n-m}{n}$

The expected number of trials for one successful request is:

$E[total\ requests] = \sum\limits^{n-1}_{m=0}\frac{n}{n-m}$

Taking out "n" it becomes a harmonic equation:

$$
E[total\ requests]=n\left(\frac{1}{n} + \frac{1}{n-1} + \frac{1}{n-2} + ... + \frac{1}{2} + \frac{1}{1}\right) = n\sum\limits_{k=1}^{n}\frac{1}{k}=nH_n
$$

Plugging in n=7 and solving, it results in:

$E[total\ requests]=7+3.5+2.333+1.75+1.75+1.4+1.167+1=\frac{363}{20}=18.15$

## 2. WebRTC

### 2.a

Signaling is used for discovery when devices on different networks try to locate one another. The set-up messages
used to negotiate media format is done via Signaling.

WebRTC or Signaling is typically implemented with the help of a go-between. This is usually a web server (application)
that connects two browsers. Sometimes the web servers (applications) may be different and try to identify each other first,
then connect their clients.

