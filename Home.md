Task 1

1)I have installed Kali linus instead, nmap and wireshark are installed by default

2)My loacal ip address range 16 address (Netmask=/28)

3)Ran nmap tcp syn scan on my ip address with /24 netmask, 3 hosts are active 
2 hosts all ports are in ignored states and one host has open tcp port 53(DNS)


4)saved all the ipddress with open ports

5)analysed with Wireshark tcp scan ,every open port sends rst packet when sent tcp sun meaning port is open

6)open port was tcp 53 which used DNS protocol 

7)if the port is open
exploits can be any type 
*Brute-force login attempts if exposed to internet.
*if you run a local web server, outdated software could be exploited.

8) saved files