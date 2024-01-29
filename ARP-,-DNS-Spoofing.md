## Tools Used

### ETTERCAP
> Ettercap is a comprehensive, open-source network security tool used for analyzing, monitoring, and manipulating network traffic in a computer network. Originally developed for Unix-like operating systems, it has since been adapted for Windows as well. Ettercap operates as a man-in-the-middle (MITM) attack tool, allowing cybersecurity professionals, penetration testers, and ethical hackers to inspect and modify data as it passes through a network.

### Familiarization with tool

![image](https://github.com/udayk01/CYBER-SECURITY-LAB/assets/52235763/c7a0e531-e76a-40fb-8f47-ed54fa99d34f)

>> So here we set the interface on which have to start sniffing and related attacks. Then we start sniffing on the interface.

## ARP Spoofing
> ARP spoofing is the process of linking an attacker’s MAC address with the IP address of a legitimate user on a local area network using fake ARP messages. As a result, data sent by the user to the host IP address is instead transmitted to the attacker.

### Cause of the attack
> The main cause of ARP spoofing attacks is the fundamental trust issue within the Address Resolution Protocol (ARP) itself. ARP is a network communication protocol that helps devices translate IP addresses, which are easy for humans to remember, into MAC addresses, which are the unique identifiers used by network devices.

### Prevention
> We can prevent it by implementing the IDS(Intrusion detection system). Using the Arp-spoof detecting software.

### Performing the attack
> First we discover all the hosts and choose the target on which we want to perform Arp spoofing attack.

![Screenshot 2024-01-29 221725](https://github.com/udayk01/CYBER-SECURITY-LAB/assets/52235763/e4085e27-a118-4b02-89af-339f265d1767)

![image](https://github.com/udayk01/CYBER-SECURITY-LAB/assets/52235763/45070b80-16f8-4070-980b-bcade2e5b688)

>> So here the target is 192.168.142.2 and the target gateway is 192.168.142.131

![image](https://github.com/udayk01/CYBER-SECURITY-LAB/assets/52235763/628885ae-6624-444c-ba1e-1012efdf08b1)

>> After we set the targets perform ARP poisoning.

![Screenshot 2024-01-29 222544](https://github.com/udayk01/CYBER-SECURITY-LAB/assets/52235763/0c8f6ae3-0a39-49dc-8205-a9178f3080f3)

>> In the Victim we are logging in on an HTTP 

![image](https://github.com/udayk01/CYBER-SECURITY-LAB/assets/52235763/38ecdcce-9026-4e99-be39-4832ee77876b)

>> As we can see the ETTERCAP has captured the username and password

![image](https://github.com/udayk01/CYBER-SECURITY-LAB/assets/52235763/6ba113c1-1baf-4c7e-a04a-b5eadf22cd0d)

### Splunk Logs
![image](https://github.com/udayk01/CYBER-SECURITY-LAB/assets/52235763/6349199d-f15a-4857-8d00-33f837b73d6a)












