* Simple Network Management Protocol
* Purpose is to collect, organize and change behavior of devices in the network
* Stateless protocol
* Susceptible to IP spoofing and replay attacks
* Versions 1, 2 and 2c offer no encryption -> information can be intercepted over a network
* Example of devices that usually support SNMP: cable modems, routers, switches, servers, printers, etc
* MIB (Management Information Base) :  database is organized hierarchically. 
* MIB contains extensive information on every device on the network.

# Scanning for SNMP
* **Nmap**

`nmap -sU --open -p 161 <target_ip>`

* **onesixtyone** - sends SNMP requests to multiple IP addresses, trying different community strings and waiting for a reply. 

`./onesixtyone -c dict.txt <target_ip>`


# References
* https://en.wikipedia.org/wiki/Simple_Network_Management_Protocol
* https://www.paessler.com/info/snmp_mibs_and_oids_an_overview  
* https://github.com/trailofbits/onesixtyone
* https://null-byte.wonderhowto.com/how-to/hack-like-pro-crack-private-public-snmp-passwords-using-onesixtyone-0150332/
