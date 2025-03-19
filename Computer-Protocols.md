# Basic Computer Protocols

Network Protocols Explained: Networking Basics: https://www.youtube.com/watch?v=1zVZ9cWFnCc by WhiteboardDoodles

HTTP/HTTPS: Hypertext Transfer Protocol (Secure)
  - Enables the transfer of web pages from a server to a browser
  - Operates as a request response protocol where a clinet (such as a web browser) sends a request to a server and the server responds with the requested reasources. (Like HTML pages, images, etc.)
  - Hypertext Transfer Protocol Secure (Secure version of HTTP) adds a layer of encryption using SSL and TLS to protect the data being transfered.

FTP: File Transfer Protocol
  - Used for the transfer of files between a client and a server over the internet or within a local network
  - Operates on a client-server model where the client initiates a connection to the server to upload/download files
  - FTP supports both anonymous and authenticated acess (Needing or not needing username/password)
  - FTP lacks encryption making it less secure for sensitive file transfers (For secure file transfers use: FTPS or SFPT)

SMTP: Simple Mail Transfer Protocol
  - Standard protocol for sending and relaying email messages across networks
  - Operates as a push protocol where an email client (Like outlook or gmail) connects to an SMTP server to send messages to the recipient's mail server
  - Ensures emails are correctly routed and delivered to the intended destination (Handles outgoing mail but is normally paired with protocols that handle the retreival of incoming mail like: IMAP or POP3 (see below))
  - Does not provide encryption (Secure versions: SMTPS)

DNS: Domain Name System
  - Translates human readable domain names (like www.example.com) into IP addresses that computers use to locate and communicate
  - The internet's "phone book"
  - This proccess happens almost instantly

DHCP: Dynamic Host Configuration Protocol
  - Auto assigns IP addresses and other network configuration parameters to devices on a network (allowing them to communicate efficiently)
  - When a device, like a computer or smartphone, connects to a network, the DHCP server dynamically assigns it an available IP address from a predefined range, along with necessary details such as the subnet mask, default gateway and DNS server.
  - This automated process simplifies network management by eliminating the need for manual IP address configuration, reducing conflicts and ensuring that each device has the correct network settings to operate smoothly.

SSH: Secure Shell
  - A network protocol that is used to securley access and manage remote servers and devices over an unsecured network.
  - Provides a secure channel in which users can execute commands, transfer files, and perform administrative tasks on remote machines.
  - SSH encrypts all data exchanged between the client and server
  - By using strong authentication methods such as passwords or cryptographic keys, SSH ensures that only authorized users can access the remote system

TCP/IP: Transmission Control Protocol / Internet Protocol
  - A foundational suite of protocols that underpins most modern networks, including the internet
  - TCP enables reliable data transmission by breaking data into packets, ensuring they arrive in order, and handling any errors that occur during transmission.
  - The IP part of the suite handles addressing and routing, ensuring packets reach their correct destination across diverse networks

POP3/IMAP: Post Office Protocol 3 / Internet Message Access Protocol
  - These are two protocols that help you access your emails from a mail server
  - POP3 downloads email to your device and usually removes them from the server (so you can read them offline), but limits access from other devices
  - IMAP keeps your emails on the server and syncs them across all your devices so you can access your messages from anywhere
  - SMTP, covered earlier, is used to send emails to the server, while POP3 and IMAP are used to retrieve them from the server. Together, these protocols work to ensure you can send and receive emails effectively.

UDP: User Datagram Protocol
  - A communication protocol used in computer networks that allows for fast and connectionless data transmission
  - Unlike TCP, UDP does not establish a connection before sending data, nor does it guarantee delivery, order, or error checking of packets.
  - Therefor UDP is more efficient for applications where speed is critical and data loss is acceptable such as live video streaming, online gaming, or voice-over-IP services.
  - UDP's simplicity and low overhead makes it ideal for real-time applications where performance is more important than accuracy

ARP: Address Resolution Protocol
  - A network protocol used to map an IP address to a physical MAC address within a local network.
  - When a device wants to communicate with another device on the same network, it needs to know the recipient's MAC address. ARP helps by sending out a broadcast request asking "Who has this IP address?" The device with the matching IP address responds with its MAC address, allowing the communication to proceed.
  - ARP is essential for enabling seamless communication between devices on a local network.

TELENET
  - An older network protocol that allows users to remotely access and manage devices over a network using a command-line interface.
  - Unlike modern protocols telenet does not encrypt the data being transmitted which includes sensitive information like login credentials.
  - Because of this lack of security telenet is (generally) considered outdated and insecure making it less suitable for use in today's enviroments where security is a priority.

SNMP: Simple Network Management Protocol
  - A network protocol used for managing and monitoring network devices (Such as: router, switches, and servers)
  - It allows network admins to collect performance data, monitor device status, and configure network hardware from a centeralized management system.
  - SNMP operates using a client-server model where the managed devices (agents) send information to a network management system (NMS) upon request or periodically.

ICMP: Internet Control Message Protocol
  - A network protocol used to send error messages and operational info about network communication
  - It operates as part of the IP suite and is essential for diagnosing and managing network issues
  - ICMP helps in troubleshooting network connectivity problems by providing feedback on the status of data transmissions (EX: "ping" and "traceroute")

NTP: Network Time Protocol
  - A network protocol used to synchronize the clocks of computers and network devices over a network.
  - It ensures that all devices on a network have a consistent and accurate time which is crucial for various applications such as logging events, coordinating transactions and scheduling tasks.
  - NTP operates by allowing devices to communicate with time servers which provide the correct time based on highly accurate sources like atomic clocks.
  - By maintaining synchronized time across a network, NTP helps in preventing errors and inconsistencies that could arise from time discrepancies, thereby ensuring smooth and reliable operations.

RIP & OSPF: Routing Information Protocol & Open Shortest Path First
  - RIP is a simpler, distance-vector protocol that determines the best path for data by counting the number of hops between the source and destination.
  - However, it has limitations in larger networks due to its slower convergence and maximum hop limit of 15.
  - OSPF, on the other hand, is a more advanced, link-state protocol that uses a cost-based metric to determine the shortest and most efficient path for data. It’s faster, more scalable and better suited for complex networks.