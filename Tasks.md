Task 1

1)I have installed Kali linus instead, nmap and wireshark are installed by default

2)My loacal ip address range 16 address (Netmask=/28)

3)Ran nmap tcp syn scan on my ip address with /24 netmask, 3 hosts are active 
2 hosts all ports are in ignored states and one host has open tcp port 53(DNS)


4)saved all the ipddress with open ports

5)analysed with Wireshark tcp scan ,every open port sends rst packet when sent tcp sun meaning port is open

6)open port was tcp 53

Task 2

1)It was pretending to legitimate public domain but its not just a letter difference 
2)Email was creating a sense of urgency to user as if his account is in danger and asking to call a number to resolve it 
3)There is also link redirecting to a legitimate portal but is not domain name is odd
4)Asking for private credentials and attact their credit card details   
5)email is poorly written
6)Phishing email datasets are available online to verify
7)Checked Received lines and not originating from public domain name 
8)SPF record is also not proper
9)used Phishtool to analyse content and header