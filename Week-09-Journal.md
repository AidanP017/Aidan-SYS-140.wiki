**A Recap of System Utilities**

As established, many operating systems include programs known as utility programs, a form of system software that enable users to perform maintenance tasks related to computer management. The most common utility functions and their purposes are outlined below.
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-85ffc502-7fff-3eac-1c27-5e38086d0ba0"><div dir="ltr" style="margin-left:0pt;" align="left">

Function | Purpose
-- | --
File Manager | Manages files by displaying multiple files on a storage medium, organizing files in folders, configuring and sorting files and folders, and creating shortcuts for files.
Search Utility | Locates files based on specific criteria like words contained in the file, the date of the file’s creation or modifications, the size of the file, the location of the file, or the owner or author of the file.
Image Viewer | Allows users to display, copy, and print graphic file content like a photo and allows images to be seen without using an image-editing program.
Disk Clean-Up | Locates and removes unnecessary files like downloaded program files, temporary internet files, or any files that are unused or undesirable from system storage.
Uninstallation | Removes programs and any associated entries—information recorded whenever the operating system installs a program.
Disk Defragmentation | Reorganizes files and unused space on a hard disk so the operating system can access data more quickly and thus improve program performance.
Utility Back-Up & Restoration | Allows users to copy or back up files or a hard disk in its entirety to another storage medium like an external hard drive, optical disc, USB flash drive, or tape to free up storage space. Backup files must be restored to their original form in order to be used in the future.
Screensaver Setup | Displays moving images on a computer screen when no keyboard or mouse activity occurs for a certain period of time. Users can even configure their screensavers to require a password to deactivate and strengthen security.
Personal Firewall | Detects and protects a computer from unauthorized instructions and monitors every transmission to and from a computer system.
Antivirus Programs | Provides integral protection for a computer against viruses and removes any found in memory or incoming files.
File Compression | Shrinks the size of a file to free up storage space and improve system performance.
Media Player | Allows images and animations to be viewed, audio to be listened to, and videos to be watched. It can also organize media files, convert said media files to different formats, allow media to be purchased from an online store, burn audio CDs, and transfer media to portable players.

</div></b><!--EndFragment-->
</body>
</html>

**An Overview of Networking**

Networks are found all around the world and can include anything from roads and interstate highways to telephones, electricity, cellular connectivity, and air traffic control. Networks make up two or more devices that communicate with each other and share responses. They also allow devices to share files, communicate via email, browse the Internet, share printers and scanners, share modems, and access various applications and files.

Networks can ultimately be divided into these major categories as highlighted in the table below.
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-fc7dfdf4-7fff-ec9f-8151-9ddbd8c4ae70"><div dir="ltr" style="margin-left:0pt;" align="left">

Network Type | Description
-- | --
Personal Area Network (PAN) | Used by personal devices such as keyboards, mouses, television, cell phones, laptops, desktops, mobile devices, and pocket video games to communicate in close proximity through wired or wireless networks (i.e. using a Bluetooth keyboard with a PC).
Local Area Network (LAN) | Used for a group of devices to share resources in a single area like a room, home, or building. It can be wired or wireless (i.e. Ethernet or computers in a networked classroom).
Metropolitan Area Network (MAN) | Used to connect between sites within the same city and simultaneously connects multiple LANs. It can be wireless or use a fiber-optic cable (i.e. multiple college campuses connected in a city).
Wide Area Network (WAN) | Used to communicate between LANs on a large geographic scale (i.e. two remote locations connected as part of the company network).
Wireless LAN (WLAN) | Purely used wirelessly and consists of an access point and some wireless devices including laptops, desktops, and smartphones. It can be short range (i.e. Bluetooth) or a wider range (i.e. a wireless network for a home or business).
Wireless WAN (WWAN) | Used for wireless connections for a large geographic area and uses a mix of technologies such as cellular or WiMAX.

</div></b><!--EndFragment-->
</body>
</html>

**Network Topologies**

Networks are wired by the physical network topology and can include the star topology, extended star topology, hierarchical topology, ring topology, bus topology, and mesh topology. Ethernet is the most common type of LAN and is used with the star topology. With Ethernet, each network device connects to a central device like a hub or a switch which both contain two or more RJ-45 network jacks. When a workstation sends data to a hub, the hub broadcasts the data out of every port except for the port that is responsible for originally transmitting the data. But because a hub is susceptible to collisions, using a switch is better since it holds a table of addresses, observes each data frame effectively, and specifically eliminates collisions.

In a star topology, each network device uses cables that connect between the device and the hub or switch. But in the event that either of the latter components fail, the network will go down. Ultimately, more cables are used in writing a star topology than in writing a bus topology but the cables are essentially made of cheaper material by comparison. In the event that one network device fails, star topologies are easy to troubleshoot since the problem will lie in the device, cable, or hub/switch port. And in the event that multiple network devices fail, then the problem is associated with the device that connects them together—the hub or the switch.

**The OSI Model**

To manage network communications, the International Organization for Standardization (ISO) developed a model known as the Open Systems Interconnect (OSI) Model. The OSI Model is instrumental to information transfer across the network and sets several guidelines. These guidelines include how transmission media are arranged and interconnected, how network devices with different languages communicate, how network devices contact one another, how and when data is transmitted across the network, how data is sent to the correct device, and how it is recognized that transmitted data was properly received.

The OSI Model has seven layers that include application, presentation, session, transport, network, data link, and physical. Each layer ultimately provides some functionality to the layer above it. For example, if communications need to be performed in the network layer, then the physical and data link layers must be used prior to doing so. In summation, the bottom three layers (physical, data link, and network) handle the physical delivery of data across a network while the top four layers (transport, session, presentation, and application) handle the process of providing accurate data delivery between computers and their individual processes. The table below better distinguishes each of the layers.
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-cce729d3-7fff-e548-857a-3f22b38a6a8e"><div dir="ltr" style="margin-left:0pt;" align="left">

OSI Model Layer | Description
-- | --
Application | Provides network services like file, print, and messaging to any software application running on the network. Firewalls operate at this layer.
Presentation | Translates data from one character set to another character set.
Session | Manages all of the communication and synchronization between network devices.
Transport | Provides the mechanisms for data transfer such as reliability and error correction.
Network | Provides path selection between two networks. Routers reside here and send data toward the destination network.
Data Link | Encapsulates bits into frames and can also provide error control. MAC Address and switches reside and operate here.
Physical | Defines the process in which bits are transferred and received as well as defines the network media, connectors, and voltage levels.

</div></b><!--EndFragment-->
</body>
</html>

**The TCP/IP Model**

To communicate data, a network protocol such as Transmission Control Protocol/Internet Protocol (TCP/IP) is utilized. The TCP/IP Model is the most common network protocol and a requirement for accessing the Internet. On top of Transmission Control Protocol and Internet Protocol, this model also uses Dynamic Host Configuration Protocol (DHCP), File Transfer Protocol (FTP), and Hypertext Transfer Protocol (HTTP) to effectively communicate data. Compared to the OSI Model, the TCP/IP Model only has four layers which makes it easier to use and understand in the face of networking. The four model layers are described below.
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-5eb4eb0c-7fff-6944-3649-9e84ac63c62a"><div dir="ltr" style="margin-left:0pt;" align="left">

TCP/IP Model Layer | Description
-- | --
Application | Formats data specific for the purpose. Protocols include HTTP, Telnet, DNS, HTTPS, FTP, TFTP, TLS, SSL, POP, SNMP, IMAP, NNTP, and SMTP.
Transport | Adds port numbers in the header so the application that sends data can be identified and placed in a window by the computer. Protocols include TCP and UDP.
Internet | Adds a source and destination IP address to identify the source and destination network devices.
Network Access | Defines the type of connector used and defines how to format the data for the network used based on the connector.

</div></b><!--EndFragment-->
</body>
</html>

**Network Addressing**

Network adapters typically have two types of addresses assigned to them: a MAC address and an IP address.

A MAC address is a 48-bit number burned into a chip located on a NIC and represented in hexadecimal form. The first 24 bits of the address usually represent the manufacturer.

An IP address is a much more organized way of addressing a computer and can be considered two types: IPv4 (IP version 4) and IPv6 (IP version 6). The IPv4 address is a 32-bit number represented in dotted decimal notation. It is entered into a NIC’s configuration parameters and is used with multiple networks connected to the Internet—which can be individually accessed. The IPv6 address is a 128-bit hexadecimal number that is used by corporate devices and some Internet service providers. When one is assigned to a NIC, it is classified as a link-local address which is used to communicate on a particular network—not devices on a different network.

IPv4 addresses are grouped into five classes: A, B, C, D, and E. The former three addresses are used by network devices, the second to last address is used to multicast, and the latter address is used for experimentation. The type of IP address used by a device can be determined by identifying the first number in the dotted-decimal notation sequence. Class A addresses have first numbers from 0 to 127, Class B addresses have first numbers from 128 to 191, and Class C addresses have first numbers from 192 to 223.

On the other hand, IPv6 addresses have sets of four digits that represent 16 bits. Anywhere there are three digits, there is a zero in front that has been left off. (13e —> 013e). Anywhere there are double colons (which is only represented with one set in the full address), a string of zeros has been omitted completely.

Addresses are also classified as private and public addresses. Private addresses are used inside of a home or business and are not allowed to be transmitted across the Internet. By contrast, public addresses are what private addresses are translated to when they are seen on the Internet.

**IP Addressing**

To further discuss IP addresses, they are broken down into two major parts: the network number and the host number. The network number represents a portion of an IP address that identifies which network the computer is on, while the host number represents the specific computer on the network itself.

Depending on the IP address class, a certain number of bits will be used to represent the network and host number. With Class A IP addresses, the first 8 bits represent the network portion while the remaining 24 bits represent the host number. With Class B IP addresses, the first 16 bits represent the network portion while the remaining 16 bits represent the host number. And with Class C IP addresses, the first 24 bits represent the network portion while the remaining 8 bits represent the host number.

It is important to recognize that no device can have a host number of 0 because that number represents the network. And no device can have a host number of 255 because that represents the broadcast address which is the IP address that communicates with all devices on a particular network. In addition to assigning an IP address to a computer, a subnet mask must also be assigned which is a number used by a computer to determine which part of the IP address represents the network and which part represents the host. The default subnet mask for a Class A IP address is 255.0.0.0, 255.255.0.0 for a Class B IP address, and 255.255.255.0 for a Class C IP address. The table below simplifies this information.
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-23c3e2f1-7fff-6e9f-757f-53985a848f35"><div dir="ltr" style="margin-left:0pt;" align="left">

Class | First Number | Network/Host Number | Subnet Mask
-- | -- | -- | --
A | 0 to 127 | N.H.H.H | 255.0.0.0
B | 128 to 191 | N.N.H.H | 255.255.0.0
C | 192 to 223 | N.N.N.H | 255.255.255.0

</div></b><!--EndFragment-->
</body>
</html>

**Network Troubleshooting**

There are many ways to troubleshoot a network. One way is to determine how many devices are affected. If a network port is suspect, then another cable can be tried or a loopback plug can be used to test the port.

Various commands can also be utilized to troubleshoot a network. One is the ping command which checks connectivity around the network and determines whether the network path is available, if any delays are apparent, and whether or not the remote network device is reachable. If the ping command is unsuccessful, then that indicates there is a problem somewhere between the workstation and the server. A ping command will ultimately be successful if it informs you that the connection between the workstation and the switch is good, working, and the server is functioning. A ping command can also test an NIC and the TCP/IP protocol running on it. If the ping command is successful here, you will get a message from the IP address and the TCP/IP protocol stack will work correctly on the NIC.

The ipconfig command can also be used which views the current IP configuration on a Windows computer and the ipconfig /all version of the command can see both wired and wireless NICs if both are installed as well as MAC addresses. If a network device does not get an IP address properly from the DHCP server, the ipconfig /release command followed by the ipconfig /renew command can be used to readjust the DHCP server.

Other useful commands include the tracert, nslookup, net, and netdom commands, among many. The tracert command displays the path a packet takes through the network and allows you to see where a fault is occurring in a larger network as well as that network’s latency. The nslookup command helps with DNS server troubleshooting and enables you to see domain names and their associated IP addresses. The DNS is identified as having a problem if the Internet site can be contacted using its IP address but not by its name. The net command manages nearly everything on a network and can be associated with the following commands:
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-c29052b5-7fff-4787-eacf-af15f74e5db0"><div dir="ltr" style="margin-left:0pt;" align="left">

Command | Description
-- | --
net help | Used to get help for the net commands.
net computer | Used to add or remove a computer from a Microsoft-branded domain.
net config | Used to display information about the Workstation service or the Server.
net stop | Used to fully stop a network service.
net start | Used to fully start a network service.
net share | Used to create, remove, or view share resources associated with a network.
net use | Used to map a drive letter to a resource from a network.
net user | Used to manage the accounts of users.
net view | Used to view the network devices.

</div></b><!--EndFragment-->
</body>
</html>

Lastly, there is the netdom command which can be used to manage workstations in a domain environment. Some of the most popular commands associated with it are shown below.
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-0ffd8f77-7fff-904c-8787-a99aaa4e86cf"><div dir="ltr" style="margin-left:0pt;" align="left">

Command | Description
-- | --
netdom add | Used to add a workstation account to the domain.
netdom remove | Used to remove a workstation from the domain.
netdom reset | Used to reset the connection between a network domain controller and a workstation.
netdom resetpwd | Used to reset the account password of the computer.
netdom verify | Used to verify the connection between a Microsoft domain controller and a workstation.
netdom join | Used to get a workstation to join a domain.
netdom renamecomputer | Used to rename a computer and the account associated with its domain.

</div></b><!--EndFragment-->
</body>
</html>

There is also the case where NICs can be troubleshooted by using a number of methods, some of the most notable including testing the NIC using the ping localhost command, pinging another device on the same network, pinging the default gateway or a device on a remote network, identifying the location of a fault in a company with the tracert command, checking the status lights, checking the cables, updating the device drivers, or checking the IP address with the ipconfig command.

**Guiding Questions**

I would classify Champlain’s network as LAN because it is used for a group of devices to share resources over a small network in a local area. Champlain’s network is not PAN because it is not personal to the user like Bluetooth would be. And it is not WAN because the network does not cover a large geographical area but rather a local private campus. Not to mention, WAN usually involves more than one remote location that is connected as part of a company network. Seeing as Champlain is not that or something that is personally networked, its network being classified as LAN ultimately makes the most sense.

Between the OSI and TCP/IP Model, the OSI Model seems to be more useful for describing networks because it is more specified and its separate layers are less confusing to identify. Although the TCP/IP Model does use numerous protocols and has fewer layers which can make it easier to use when handling networks, it does not describe networks as well as the OSI Model does since that model better segments each layer of the network’s functions and consequently allows you to focus on just one segment when troubleshooting or trying to make sense of the model. It might sound more complex on paper, but it is ultimately more straightforward and simple to categorize when describing networks.

In order to diagnose a problem involving trouble connecting to a website, the first thing I would do is troubleshoot the network’s topology and determine if anything is wrong or faulty with the devices, cables, or hub/switch ports associated with the topology. This is usually a good place to start since topology failure can instantly bring down a network. If that did not fix the problem, I would use the OSI Model—over the TCP/IP Model—and determine if anything is wrong with the network layer and troubleshoot it. I would ultimately choose to use the OSI Model in this case since it can more specifically target the network layer of the server and analyze its properties. A third way I would troubleshoot this problem is by identifying what numbers are represented in the network’s IP address. An incompatible host number could throw off the network so it is important to ensure that the numbers are correct. The last approach I would take to troubleshoot this problem is using commands in the command prompt. I would test the ping, tracert, and net commands since each concern network connectivity, fault occurrence, and system management in some form. And if needed, I could use other net commands that more specifically target the problem like net config and net view. Although these are a lot of methods, having options to troubleshoot is important and one of these four methods will likely be able to solve the problem.