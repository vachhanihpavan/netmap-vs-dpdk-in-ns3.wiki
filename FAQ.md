We have listed all the questions we faced and tried to resolved below for reference:

### Q1: What is kernel latency?
Generally, we don't include kernel latency while calculating round trip time as it is negligible. But in specialised scenarios like datacenters, requirement is to process millions to packets per second. There, kernel latency can become a bottleneck. The speed of vanilla Linux kernel networking is not sufficient for more specialized workloads especially since the network cards are capable of handling a much higher throughput. Modern 10Gbps NIC's can usually process at least 10M pps.

So, we need to bypass the kernel in order to improve the performance.

### Q2: Why kernel bypassing is required?
Originally devices could handle 10 Mbits of traffic in a single second. If you assume a default MTU of 1500 bytes and that every packet was that size (depending on your workload, this can easily be a bad assumption), then that means that a device could in theory receive about 833 packets in a given second (10 Mbit/s * 1,000,000 bits/Mbit / 8 bits/byte / 1500 bytes/packet).

For every packet/some packets received, interrupt is made by NIC to OS to copy the packets to its buffer. So if we had 833 packets per second and then we assume that each interrupt only has a single packet (the worst case), we have 833 interrupts per second and we have over 1 ms to process each packet. Okay, that's easy.

Now, we're not using 10 Mbit/s devices, we're often using 10 Gbit/s devices. That means we have 1000x more packets per second! So that means that if we have a single packet in every interrupt that's 833,000 interrupts per second. All of a sudden the time we have to just do all of the accounting for the interrupt becomes ridiculous and starts to add a lot of overhead.

Thus, we need to move the packets from NIC directly to user-space to avoid the interrupts and copies between kernel and user spaces.

### Q3: Difference between Kernel Bypassing and Zero Copy
**Zero-Copy**

When transmitting and receiving packets, all packet data must be copied from user-space buffers to kernel-space buffers for transmitting and vice versa for receiving. A zero-copy driver avoids this by having user space and the driver share packet buffer memory directly.

Instead of having the transmit and receive point to buffers in kernel space which will later require to copy, a region of memory in user space is allocated, and mapped to a given region of physical memory, to be shared memory between the kernel buffers and the user-space buffers, then point each descriptor buffer to its corresponding place in the newly allocated memory.

**Kernel-Bypassing**
The kernel bypass is when you manage yourself, in the user-space, the network stack and hardware stuff. It is hard, but you will gain a lot of performance (there is zero copy, since all the data are in the user-space). So, kernel-bypassing uses zero copy but it is faster as the application handles everything and kernel has no control.

### Q4: How NIC works with linux kernel?
