## End Report
## Initial work of running sample applications

We started off running most of the sample applications that we expected were easy to run like hello-world, l2fwd, exception path etc.

1. Steps to set Hugepages permanently using the following instructions (involves changing kernel parameters, ensuring system supports required hugepages is a must) : https://github.com/lagopus/lagopus/blob/master/docs/how-to-allocate-1gb-hugepages.md  -  or set hugepages manually from the dpdk-setup.sh script.
2. Exception Path :
  * ./build/exception_path -c f -n 8 --vdev=net_tap0,iface=eth0 --vdev=net_tap1,iface=eth1 --vdev=net_tap2,iface=eth2 --vdev=net_tap3,iface=eth3 -- -p 3 -i 3 -o c;
  * (in another terminal)  kill -s USR1 <pid> ; use ps -al ; set tap devices up. Will work.
3. L2fwd Sample Application : 
  * ./l2fwd -l 0,1,2 --master-lcore 0 --vdev=net_tap0,iface=eth0 --vdev=net_tap1,iface=eth1 -- -p 0x3
4. Basic Forwarding : 
  * ./basicfwd -c 1 -n 4 --vdev=net_tap0 --vdev=net_tap1 -- -p 0x3 --no-mac-updating
5. RX/TX callbacks : 
  * ./rxtx_callbacks/build/rxtx_callbacks -c 1 -n 4 --vdev=net_tap0 --vdev=net_tap1 -- -p 0x3 -- [-t]
6. Flow Classify : 
  * ./build/flow_classify -c 4 -n 4 --vdev=net_tap0,iface=eth0 --vdev=net_tap1,iface=eth1 -- --rule_ipv4="ipv4_rules_file.txt" -- -p 0x3
7. Flow Filtering : 
  * ./flow_filtering/build/flow -l 1 -n 3 --vdev=net_tap0
8. L2fwd with Crypto :  
  * sudo ./l2fwd-crypto -c 0x3 -n 4 --vdev=net_tap0 --vdev=net_tap1 --vdev=crypto_aesni_mb0 --vdev=crypto_aesni_mb1 -- -p 0x3 --no-mac-updating
9. L2fwd with core load statistics : 
  * sudo ./l2fwd-jobstats -l 0-3 -n 4 --vdev=net_tap0,iface=eth0 --vdev=net_tap1,iface=eth1 --vdev=net_tap2,iface=eth2 --vdev=net_tap3,iface=eth3 -- -p ffff -l
10. L3fwd : 
  * ./l3fwd -l 0,1 -n 4 --vdev=net_tap0,iface=eths --vdev=net_tap1,iface=ethc -- -p 0x3 --config=”(0,0,0),(1,0,1)”

## Steps taken after problem statement was changed
Soon after the problem statement was changed, we began running forwarding applications again, but this time with the DPDK packet generator. We had troubles installing and running pktgen initially, some of them (and the eventual solutions we found) being:
  * Not understanding the command line parameters properly (read dpdk docs)
  * Running pktgen and the forwarding application as primary process (found about the process type command line parameter and by using file prefixes)
  * Error message reading “Failed to probe net_tap devices”. So we used --file-prefix instead of --proc-type so that we could be able to run both the packet generator and sample app simultaneously.
  * Errors due to lack of hugepages memory

### L2FWD Crypto
1. l2fwd crypto was an application that we were finding difficult to run initially simply because we thought that our system required the crypto device drivers pre-installed. We later spoke to Archit and he guided us by sending links to install crypto drivers on the system.
2. After reading the documentation it was easy to set up these crypto devices using dpdk and after binding the devices to non-kernel drivers, we were able to run the l2fwd-crypto sample application.

### Running L3fwd application
First run Pktgen, then use two bridges and connect the ports. Initially the destination MAC address for the transmitting port of pktgen is set as the MAC address of the receiving port of l3fwd sample application. The internal LPM table helps route the incoming packets to the respective port (we had to take care to set IP addresses according to the static LPM table). We need to set the destination MAC address of the transmitting port of the L3fwd application to that of the receiving port of the pktgen application after bridging these two ports together. Running the pktgen application using the CLI provided by pktgen application will yield the required results. We used the bmon utility to monitor the ingress and egress rates at each of the interfaces which helped in the debugging.

## Running QoS Scheduler
### QoS Scheduler 
  * The first time we ran the application we got an error stating “Cannot init mbuf pool for socket 0” despite having allocated 4GB hugepages. We also found a related issue online : http://mails.dpdk.org/archives/users/2017-November/002637.html 
  * We moved on to a different approach to run qos_sched alongside pktgen, this was using VMs to run the application and pktgen running on the pc (host). We had problems initializing hugepages in the beginning on VMs and we had to make decisions on how much of hugepages to allocate to the VMs and the system because of hardware constraints.
  * The default mempool size of the QoS scheduler application once again wasn’t compatible with our hardware.We had to explicitly limit msz parameter to 2048 because the default size (2097152) was too big for the hardware that we had.
  * Once this was done we were able to initialize hugepages according to the requirements of the application and the pktgen, we tried running qos on the VM and received an error stating “Unable to config sched subport 0, err=-2”, and this was because the profile.cfg file had configuration of ports and subports incompatible with our hardware. We did realize that we had to drastically change the default values in the profile.conf file to cater to our hardware requirements, so we had to change several values like tb rate, tb size, tc rate etc. This was done by looking up source code and understanding why the above error was occurring and decreasing the rates and sizes proportionally. We were then able to successfully run qos_sched along with pktgen.
  * The next step was to obtain the statistics of QoS with timestamp attached to every output. This is done by writing a script and using shell commands like tee and ts. And also we were tasked to display QoS statistics like queue length, queue delay, packet drops, drop probability, throughput in bytes and packets. To obtain this we had to edit the main.c and stats.c code of qos_sched application. We had to invoke methods present in stats.c namely - qavg_subport() and subport_stat() to print out stats. 
  * Finally we wrote a shell script which does the following:
    * Setting up environment variables to help build dpdk
    * Includes an Expect script called script.exp to do the following
      * Building dpdk from scratch
      * Initializing the required driver module
      * Binding the network devices to the driver module
      * Setting up hugepages to run the application
    * Runs qos_sched with the required command line parameters, includes timestamp in every output obtained and simultaneously stores it in a file and displays it on the terminal.



