## Week 1: 23rd February - 28th February 2019
- Met seniors to get an idea of their major project topic, and got our project topic finalized.
- Read about the concepts involved in the project and interacted with the mentors to clear the doubts we had. We read about the following topics:
  1. Software Defined Networking
  2. Network Function Virtualization
  3. Kernel Bypassing Techniques
  4. Packet flow via NIC in Linux kernel
  5. Packet flow via NIC in DPDK and Netmap
- Read on the usage of DPDK library in real environments: [Alibaba's load balancer](https://www.alibabacloud.com/blog/high-performance-dpdk-based-server-load-balancing-for-alibaba-singles%27-day-shopping-festival_593984), [ScyllaDB](http://seastar.io/networking/)

## Week 2: 1st March to 7th March 2019
Simulations were run for both netmap and DPDK in ns-3 and graphs plotted for the same.
- netmap in ns-3: 
   * Installation steps are detailed [here](https://github.com/vachhanihpavan/netmap-vs-dpdk-in-ns3/wiki/netmap-with-ns-3).
   * Problem encountered: The simulation showed a decrease in throughput from around 600Mbps to less than 100Mbps after 30 seconds.
- DPDK in ns-3: 
  * Installation steps were referenced from [here](https://github.com/ns-3-dpdk-integration/ns-3-dpdk/wiki).
  * Throughput was obtained as expected at an average of around 800Mbps.
  * Problem encountered: The system needs to be rebooted to run the simulation a second time. 

