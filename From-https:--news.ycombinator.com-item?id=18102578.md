BitTorrent for video distribuition

* Privacy:  if Netflix used P2P, you’d be able to track which IPs had parts of which movies and start profiling Netflix customers. That would be bad.

* Slow to bootstrap: we could fix it with bittorrent capable cdn. 

* What are bittorrent error tolerance details when not using TCP, is it possible to disable extra crc checks? Popcorn time?

**Talks a lot about RTMP as a better solution for video content delivery**
The issue is whether that is consistently true for people on slower internet connections, connections with QoS or other traffic shaping methods against P2P, and those who stream on lower end hardware (old laptops / phones) or embedded devices (Amazon Firestick or smart TVs). This is where RMTP streams really shine through - they offer the performance (at the client level) and flexibility (quick swapping between bitrates within 15 seconds of chunked video) to maximize the video quality per client. As for why Netflix doesn't look to great on your connection, I can only speculate there but the reasons might be more down to congestion on your local Netflix cache server or your ISP itself than RMTP streams being inferior to BitTorrent.