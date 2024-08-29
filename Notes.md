# 2/6/2024 - Routing and Routing Protocols

Routers 
- Computers that transfer packets between different networks (IP)
- Post office analogy - zip codes
- Routers are part of layer 3 of the OSI model, makes decisions using info from IP address in packet
- Builds a table of Network IDs and IP of the next router in that direction
- Inspects packets for NetID of Ip address and sends the packet to the next router
- Doesn't need to know a whole path, just where the next router in the path is

![netijkaloi](https://github.com/rtji0/Arthur-Tech-Journal/assets/157542404/10861149-1005-4b22-985a-4dc89c4f6a66)

Switches
- Layer 2 of OSI model
- Monitor MAC addresses in a LAN and the port they use
- Forwards packets to the right port using MAC address

Routing Table necessities:
- Network Address
- Subnet Mask - Subnet mask for that network, so it knows how many bits are in a NetID
- Next Hop - Next router in the path neighboring current router
- Interface - Which of the routers own physical interfaces which it can send the packet out of to reach the Next hop
- Other data includes distance (how many hops to the network) and preference if there are more than one entries for the same route


![switchingandroutingtabbles](https://github.com/rtji0/Arthur-Tech-Journal/assets/157542404/8e35370e-ea81-44d1-bbe4-06ea55ed023c)

## 2/13/2024 - ~~all the quiz answers~~

- 48 bits in a MAC address (12 hex characters)
- MAC address is built into the NIC (network interface controller)
- Hubs go to museum, switch with a switch
- ARP begins by checking ARP cache, determine is local or distant, send to router etc
- tracert used for tracing the route to a destination using ICMP
- OSI layer 3 - physical address, routers, IP address

## 2/20/2024

- Subnet Masks indicate how many bits are used for a Network, and how many bits are used for the Host.

![Table1](https://github.com/rtji0/Arthur-Tech-Journal/assets/157542404/094c499e-4dec-493f-80d8-134c8e3feae6)

![subnetmask](https://github.com/rtji0/Arthur-Tech-Journal/assets/157542404/f8985e9c-446a-42ed-a25e-93b9e858925e)

- Network address goes into router, broadcast address is used 

## 2/23/2024
- IPs are expensive. Be stingy with em
- Most routing bone in 255.255.x.x area
- 32 bit jasndlfknsaea
Binary
- 128 64 32 16 8 4 2 1
-  1  1  1  1  1 1 0 0
- 242? no 252

## 2/27/2024
- If you need 31 hosts, don't use network with 30 hosts
- 10.x.x.x Private Address
- Not routable through internet
- 172.(16-31).x.x Also Private
- 192.168.x.x 

![dsfsdfas](https://github.com/rtji0/Arthur-Tech-Journal/assets/157542404/d1edc267-8195-4483-bacb-1cc45e55eb62)

CIDR  Subnet Addr   1st       Last     Broadcast

/22    7.8.0.0      7.8.0.1  7.8.3.254  7.8.3.255

/23    7.8.4.0      7.8.4.1  7.8.5.254  7.8.3.255

/22    7.8.6.0      7.8.6.1  7.8.7.254  7.8.7.255

/26    7.8.8.0      7.8.8.1  7.8.8.62   7.8.8.63

/26    7.8.8.64     7.8.8.65 7.8.8.126  7.8.8.127

       7.8.8.128

- Switch goes to cloud
- Static Routing -it sucks
- RIP

## 3/26/2024

IGP - Interior Gateway Protocol
EGP - Exterior Gateway Protocol


## 4/2/2024

Access vs Trunk Port

- Access is for end devices, can be assigned only one VLAN
- Trunk is between two switches, allows for VLANs to san across multiple switches
  - "tag" packets with VLAN ID

CISCO IOS Tips
- Up arrow for last command
- ? for help menu
- TAB for autocomplete command
- exit to go "up" a level
- show run (do show run in config mode) to view config file
- no (IP address) to delete IP from interface

## 4/5/2024


## 4/9/2024
- Wireless VS Wired Connections
- Wireless has methods for "handing off" connection, easier network expansion, easier setup, and is cheaper
- ieee802.org
- 

# 8/29/2024 

CIA (Confidentiality, Integrity, Availability)
AAA (Authentication, Authorization, Accounting(Who accesses and when))

## Principles of Security
- Deterrent Controls - block access to certain users
- Preventative Controls - antivirus
- Detective Controls - monitoring performance, taking note of who accesses what
- Compensating Controls - methods to protect more vulnerable applications (windows xp etc)
- Corrective Controls - to correct when something is found wrong
- Directive Controls - to give instructions to users

## Information Security Layers (DID(not moon knight))
![xf](https://github.com/user-attachments/assets/e18b3700-f0f7-460e-9e22-3d8c19ee7800)

# Types of Cyber Attackers

## Unskilled Attackers
- "Script Kiddies" easy attackers who lack technical knowledge
- Usually purchased scripts or tools
- Usually for data exfil or service disruption 

## Shadow IT
- Bypassing corporate approval for tech purchases
- Often ethical but security suffers because of it

## Organized Crime
- Intentional groups working to weaken security
- Becoming increasingly more common
- Financial gain

## Insider Threats
- People already associated with the company (employees, contractors, business partners)
- Revenge or blackmail
- Harder to recognize because of insider status

## Hacktivists
- Motivated by ideology or ethics
- Often breaking into a website to modify contents
- Sometimes retaliatory attacks

## Nation-State Actors
- APT (Advanced Persistent Threat)
- Government funded cyberattacks directed at enemy nations
- Often multiyear campaigns targeting highly sensitive info 

## Other Threat Actors
- Corporate Espionage (Competitors)
- Brokers (Selling info on weaknesses for money) 
- Cyberterrorists (Attacking computer infrastructure to cause chaos) 

# Attack Vectors 
- An attack surface that threat actors will target for attacks
- There are "mainstream" attack vectors 
- TPM 2.0
- Other attack vectors include Communication(message based) and Supply Chains(each link in a supply chain from producer to user is a possible attack vector)
- Often open-source software is targeted for supply chain attacks but adding malware and repackaging the software

# Vulnerabilities

- A vulnerability is the state of being exposed to the possibility of being attacked or harmed

- Software (often OS software, malicious updates)
- Hardware (leaving ports open, legacy platforms, end of life hardware) 
- Misconfigurations (improperly configures settings that are not corrected lead to vulnerabilities) 
- Zero-Day Vulnerabilities (vulnerabilities that can be exploited by hackers before anyone else finds it (zero days of warning) 
 - Extremely serious vulnerability
 - Isolate 

## Impacts of attacks 
- Data impacts

![whehe](https://github.com/user-attachments/assets/efd1377c-2ce2-45df-808f-a43260f54d47)

- Availability loss - financial loss
- Reputation

- Intrusion Detection Systems
- Intrusion Protection Systems

## Information Security Frameworks
- Standards to adhere to when implementing security controls in an enterprise environment

![framwork](https://github.com/user-attachments/assets/691408c7-a5a9-4640-a21b-d057a90470f5)

