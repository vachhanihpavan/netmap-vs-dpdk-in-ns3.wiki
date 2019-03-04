We have listed all the questions we faced and tried to resolved below for reference:

### Q1: What is kernel latency?
Generally, we don't include kernel latency while calculating round trip time as it is negligible. But in specialised scenarios like datacenters, the requirement is to process millions to packets per second. There, kernel latency can become a bottleneck. The speed of vanilla Linux kernel networking is not sufficient for more specialized workloads especially since the network cards are capable of handling a much higher throughput. Modern 10Gbps NIC's can usually process at least 10M pps.

So, we need to bypass the kernel in order to improve the performance.

### Q2: Why kernel bypassing is required?
Originally devices could handle 10 Mbits of traffic in a single second. If you assume a default MTU of 1500 bytes and that every packet was that size (depending on your workload, this can easily be a bad assumption), then that means that a device could, in theory, receive about 833 packets in a given second (10 Mbit/s * 1,000,000 bits/Mbit / 8 bits/byte / 1500 bytes/packet).

For every packet/some packets received, interrupt is made by NIC to OS to copy the packets to its buffer. So if we had 833 packets per second and then we assume that each interrupt only has a single packet (the worst case), we have 833 interrupts per second and we have over 1 ms to process each packet. Okay, that's easy.

Now, we're not using 10 Mbit/s devices, we're often using 10 Gbit/s devices. That means we have 1000x more packets per second! So that means that if we have a single packet in every interrupt that's 833,000 interrupts per second. All of a sudden the time we have to just do all of the accounting for the interrupt becomes ridiculous and starts to add a lot of overhead.

Thus, we need to move the packets from NIC directly to user-space to avoid the interrupts and copies between kernel and user spaces.

### Q3: Why zero-copy doesn't solve the problem? What's difference between zero-copy and kernel bypassing?
**Zero-Copy**

When transmitting and receiving packets, all packet data must be copied from user-space buffers to kernel-space buffers for transmitting and vice versa for receiving. A zero-copy driver avoids this by having user space and the driver share packet buffer memory directly.

Instead of having the transmit and receive point to buffers in kernel space which will later require to copy, a region of memory in user space is allocated, and mapped to a given region of physical memory, to be shared memory between the kernel buffers and the user-space buffers, then point each descriptor buffer to its corresponding place in the newly allocated memory.

**Kernel-Bypassing**

The kernel bypass is when you manage yourself, in the user-space, the network stack and hardware stuff. It is hard, but you will gain a lot of performance (there is zero-copy since all the data are in the user-space). So, kernel-bypassing uses zero-copy but it is faster as the application handles everything and kernel has no control.

### Q4: What NIC does?
NIC has five primary pieces or jobs to do:

1. A MAC Address that it can use to filter incoming packets.
2. A ring, or circular buffer, that packets are received into from the network.
3. A ring, or circular buffer, that packets are sent from to the network.
4. The ability to generate interrupts.
5. A way to program all of the above, generally done with PCI memory-mapped registers.

### Q5: What are ring buffers?
Rings are basically buffers of the NIC. Both of these rings are considered a type of circular buffer. With a circular buffer, the valid region of the buffer changes over time. Circular buffers are often used because of the property that they consume a fixed amount of memory and they handle the model of a single producer and a single consumer rather well. One end, the producer, places data in the buffer and moves a head pointer, while another end, the consumer, removes data from the buffer, moving the tail pointer. They occupy a fixed chunk of memory in normal system memory and when the hardware wants to access it, it will perform DMA, direct memory access. All the data that comes and goes through NIC is described by an entry in a ring, called a descriptor. The ring is made of a series of these descriptors. A descriptor is generally made up of three parts:

1. A buffer address
2. A buffer length
3. Metadata about the packet

Consider the receive ring. Each entry in it describes a place that the hardware can place an incoming packet. The buffer in the descriptor says where in main memory to place the packet and the length says how big that buffer is. When a packet arrives, a networking card will generally generate an interrupt, thus letting the operating system know that it should check the ring.

The transmit side is similar but slightly different in orientation. The OS places descriptors into the ring and then indicates to the networking card that it should transmit those packets. The descriptor says where in memory to find the packet and the length says how long the packet is. The metadata may include information such as whether the packet is broken up into one or more descriptors, the type of data in the packet, or optional features to perform.

When NIC receives the packets, it puts into the ring and interrupts the OS to check the ring. OS receives the interrupt and checks the position of hardware pointer. Then it processes the packets between its pointer and hardware pointer.

When you send packets, it's similar. The OS fills in descriptors and then notifies the hardware. Once the hardware has sent them out on the wire, it then injects an interrupt and indicates which descriptors it's written to the network, allowing the OS to free the associated memory.

### Q6: Solutions to a large number of interrupts
**Solution 1**
The first way that this is often handled is to simply do less. Modern devices have interrupt throttling. This allows device drivers to limit the number of interrupts that occur per second per ring. It sets an upper bound on interrupts per second, then the device will enforce a minimum amount of time between interrupts. For example, you wanted to allow 8000 interrupts per second, then this would mean that an interrupt could fire at most every 125 microseconds.

When an interrupt comes in, the operating system can process more than one packet per interrupt. If there are several packets available in the ring, then there's nothing that stops the system from processing multiple in a single interrupt and in fact, if you want to perform well at higher speeds, you need to. But here trade-off is minor lag till interrupt is made to the OS.

**Solution 2**
In this solution, we simply turn off the interrupts. The OS will check if there are any packets to be processed and marks the packets as processed. Then, NIC will continue storing incoming packets to the ring. Then OS will process the packets with a dedicated thread. This is called polling.

Polling works in conjunction with dedicated rings being used for classification. In essence, when the OS notices that there's a large number of packets coming in on the ring, it will then transition the ring to polling mode, disabling interrupts. The dedicated thread will then continue to poll the ring for work, consuming up to a fixed number of packets in any one poll. After that, if there is still a large backlog, it will keep polling until a low watermark is reached, at which point it will disable polling and transition back to interrupt based processing.

This concept is called New API(NAPI) is enabled from Linux kernel version 2.6. Its documentation can be found [here](https://wiki.linuxfoundation.org/networking/napi).

### Q7: What is Promiscuous mode?
In a network, promiscuous mode allows a NIC to intercept and read each network packet that arrives in its entirety. NIC stops filtering the packets according to the MC address and starts accepting all packets and puts in ring buffers. This mode is generally used to monitor the network.

### Q8: What is sk_buff data structure?
When a network card first receives a packet, it sends it to a receive queue or RX. From there, it gets copied to the main memory via the DMA (Direct Memory Access) mechanism. Afterwards, the system needs to be notified of the new packet by interrupt and pass the data onto a specially allocated buffer (Linux allocates these buffers for every packet). These specially allocated buffers are sk_buff in Linux kernel. This struct is allocated for each packet and becomes free when a packet enters the userspace. This operation consumes a lot of bus cycles (i.e. cycles that transfer data from the CPU to the main memory).

[Elixir Documentation-skbuff](https://elixir.bootlin.com/linux/latest/source/include/linux/skbuff.h)

### Q9: What are other bottlenecks other than interrupts?
Linux network stack was originally designed to be compatible with as many protocols as possible. As such, metadata for all of these protocols is included in the sk_buff struct, but that’s simply not necessary for processing specific packets. Because of this overly complicated struct, processing is slower than it could be.

Another factor that negatively affects performance is context switching. When an application in the user space needs to send or receive a packet, it executes a system call. The context is switched to kernel mode and then back to user mode. This consumes a significant amount of system resources.