We have tried to explore the netmap capabilities with ns-3. It is a SOCIS2017 project. Following are the steps we followed to setup netmap with ns-3.
These steps are referenced from [here](https://github.com/pasquimp/ns-3-dev-git/wiki#software-requirments).

1. Clone the netmap repository
`git clone https://github.com/luigirizzo/netmap`

2. Netmap provides different modes according to the network drivers used. The generic mode doesn't modify the network drivers. You can check other modes available [here](https://github.com/luigirizzo/netmap#installation-instructions).

```
cd netmap
./configure --no-drivers
```

3. Then we generate the netmap kernel mode i.e. netmap.ko with

```
make
```

4. Finally, install the netmap headers with

```
make install
```

5. Now we need to clone the ns-3 repository with the netmap support.

```
git clone https://github.com/pasquimp/ns-3-dev-git -b socis
```

6. Enter promiscuous mode, and unbind the kernel drivers from NIC and connect with netmap driver
```bash
sudo ifconfig $device_name promisc
sudo insmod netmap.ko
```
7. Change the variables(`deviceName`, `clientAddress`, `serverAddress`) in the example you are trying to run
eg. `/src/fd-net-device/examples/fd-netmap-emu-onoff.cc`. Also set the `transportProt` to either Tcp/Udp. Modify the simulation timing as per requirement.

9. On the server machine, start an `iperf` server using, 
```
iperf -s -p 8000 -i 2
```

10. Switching an interface in netmap mode requires that the raw-socket-creator program in ns-3 has sudo privileges. Then, the user must configure ns-3 with the --enable-sudo option such as in the following configuration. Build profile in ns-3 is to set as optimized to get the best throughput.

```
./waf configure --build-profile=optimized --enable-examples --enable-sudo
```