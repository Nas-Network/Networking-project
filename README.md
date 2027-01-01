# Kali Linux Fundamentals and Basic Network Connectivity Testing

This project demonstrates practical experience with Kali Linux fundamentals, basic system administration, hardware information gathering, and network connectivity testing. It explores essential Linux terminal commands and uses network diagnostic tools to examine connectivity, DNS resolution, response times, and packet loss.
Table of Contents
- Project Overview
- Network Topology
- Tools and Technologies
- Configuration Steps
- Results and Findings
- Author
Project Overview
The purpose of this project was to develop foundational knowledge of the Kali Linux operating system and gain hands-on experience using basic Linux commands for system identification, hardware inspection, resource monitoring, and network troubleshooting.

The practical exercise was divided into two main parts:
- Part 1: Linux System Fundamentals
  - Identify the current user, hostname, and working directory.
  - Examine operating system and kernel information.
  - Identify CPU architecture and hardware specifications.
  - Monitor RAM and disk space utilisation.
  - Check system uptime and load averages.
- Part 2: Basic Network Connectivity Testing
  - Test network connectivity using Google's public DNS IP address (8.8.8.8).
  - Test connectivity to google.com using its domain name.
  - Examine packet transmission, reception, response times, and packet loss.
  - Understand the relationship between DNS resolution and network connectivity.
The exercise aimed to strengthen practical Linux skills and establish a foundation for further learning in cybersecurity and IT infrastructure.
Network Topology
This project was conducted within a Kali Linux virtual machine running on an ARM64-based virtual processor.

The network connectivity tests involved communication between the Kali Linux virtual machine and external network destinations.

Environment and System Specifications:
Component	Configuration
Operating System	Kali Linux
Hostname	kali
Architecture	ARM64 (aarch64)
Kernel Version	6.19.14+kali-arm64
CPU Vendor	Apple
CPU Operating Mode	64-bit
Number of CPUs	3
Total RAM	2.8 GiB
Total Swap Memory	1.6 GiB
Main Disk Partition	/
Network Test Destination 1	8.8.8.8
Network Test Destination 2	google.com
Resolved Google IP	192.178.192.113
Basic Network Communication Flow:
Kali Linux Virtual Machine
          |
          |
     Network Connection
          |
          |
    +-----+------+
    |            |
    |            |
 8.8.8.8     google.com
(Google DNS)  (Domain Name)
    |            |
    |            |
 Connectivity  DNS Resolution
    Test        and Ping Test
Tools and Technologies
The following tools and technologies were used during the practical exercise:
- Kali Linux: Linux-based operating system used for cybersecurity and system administration exercises.
- Virtual Machine: Provided the virtual environment for running Kali Linux.
- Linux Terminal: Command-line interface used to execute system and network diagnostic commands.
- whoami: Identified the currently logged-in user.
- hostname: Retrieved the system hostname.
- pwd: Displayed the current working directory.
- uname -a: Retrieved operating system and kernel information.
- lscpu: Displayed CPU architecture and hardware information.
- free -h: Examined RAM and swap memory utilisation.
- df -h: Displayed disk space usage and availability.
- uptime: Retrieved system uptime and load averages.
- ping: Tested network connectivity and measured round-trip response times.
- Google Public DNS (8.8.8.8): Used as a destination for network connectivity testing.
Configuration Steps
1. Identify the Current User and System Environment
Opened the Kali Linux terminal and executed the following commands to identify the system environment:
whoami
hostname
pwd
Results:
- Current username: kali
- Hostname: kali
- Working directory: /home/kali
These commands provided basic information about the active user account and the current terminal location.
2. Retrieve Operating System Information
Executed the following command:
uname -a
This command displayed information about the operating system, hostname, kernel version, and processor architecture.

Key findings:
- Operating system: Linux
- Distribution: Kali Linux
- Hostname: kali
- Kernel version: 6.19.14+kali-arm64
- Architecture: aarch64
3. Examine CPU and Hardware Specifications
Executed:
lscpu
The command displayed processor-related information, including:
- CPU architecture: aarch64
- CPU operating mode: 64-bit
- Byte order: Little Endian
- Number of CPUs: 3
- CPU vendor: Apple
This confirmed that the Kali Linux virtual machine was operating on an ARM64-based virtual processor.
4. Check RAM and Swap Memory Utilisation
Executed:
free -h
This command displayed the available memory and swap space.

Results:
- Total RAM: 2.8 GiB
- RAM currently used: 659 MiB
- Available RAM: 2.2 GiB
- Total swap memory: 1.6 GiB
The results provided an overview of the system's memory utilisation and available resources.
5. Examine Disk Space Utilisation
Executed:
df -h
This command displayed information about available disk space and filesystem utilisation.

Results:
- Main partition: /
- Total disk space: 1.4 GB
- Used disk space: 0
- Available disk space: 1.4 GB
- Disk utilisation: 0%
6. Check System Uptime and Load Average
Executed:
uptime
The command provided information about how long the system had been running and its average system load.

Results:
- System uptime: 18:59:47
- Load average: 0.41, 0.23, 0.08
The load averages represent system activity over the last 1, 5, and 15 minutes, respectively.
7. Test Network Connectivity Using a Known IP Address
Executed:
ping -c 2 8.8.8.8
This command tested connectivity to Google's public DNS IP address by sending two ICMP packets.

Results:
- Destination IP: 8.8.8.8
- Packets transmitted: 2
- Packets received: 2
- Packet loss: 0%
- Average round-trip time: 22.413 ms
The successful responses confirmed that the system could communicate with the destination without packet loss during the test.
8. Test Network Connectivity Using a Domain Name
Executed:
ping -c 4 google.com
This command tested connectivity to google.com using its domain name.

Results:
- Domain name: google.com
- Resolved IP address: 192.178.192.113
- Average round-trip time: 28.363 ms
The response time was slightly higher than the direct IP connectivity test.

The difference may be attributed to different network destinations or routing paths. The domain-based test also involved DNS resolution before the ping packets were sent.

The -c 4 option instructed the ping command to send exactly four packets before stopping automatically.
Results and Findings
The practical exercise successfully demonstrated basic Linux system administration and network troubleshooting capabilities.
1. System Identification
Successfully identified the current username, hostname, working directory, operating system, and kernel version using basic Linux terminal commands.
2. Hardware and Resource Monitoring
Retrieved CPU specifications and examined system resource utilisation.

The system reported 2.8 GiB of total RAM, with 2.2 GiB available during the recorded check. Disk utilisation was reported as 0%.
3. System Performance Monitoring
Successfully retrieved system uptime and load averages using the uptime command.

The recorded load averages were:
0.41, 0.23, 0.08
4. Network Connectivity Verification
Successfully completed connectivity tests against Google's public DNS IP address and the google.com domain.
Test	8.8.8.8	google.com
Average response time	22.413 ms	28.363 ms
Packets transmitted	2	4
Packets received	2	4
Packet loss	0%	0%
Both tests demonstrated successful network communication with no recorded packet loss.
5. Key Learning Outcomes
Through this exercise, I developed a better understanding of:
- Basic Linux terminal navigation and system identification.
- Operating system and hardware information retrieval.
- RAM, swap memory, and disk space monitoring.
- System uptime and load average interpretation.
- Network connectivity testing using the ping command.
- DNS resolution and the relationship between domain names and IP addresses.
- Network response times and packet loss analysis.
Conclusion
This practical exercise strengthened my foundational understanding of Kali Linux, system monitoring, and basic network troubleshooting.

It provided hands-on experience with essential Linux commands and demonstrated how to inspect system resources and verify network connectivity.

These skills represent an important foundation for progressing into cybersecurity, particularly in areas involving system administration, infrastructure monitoring, and network security.
Author
Saheed Olayinka Nasiru
- Programme: GRC Training
- Student ID: GRC-C26-11-NA-011
- Project Date: November 27, 2026
- Location: Ontario, Canada
- LinkedIn: Connect with me on LinkedIn
- GitHub: View my GitHub Profile
