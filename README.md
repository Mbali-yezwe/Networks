# Networks

## Network topology design and simulation 

Bus Topology:  network setup where all devices are connected to a single, shared communication cable called the "bus" or "backbone". Data is sent along this bus, and every                    device receives the signal, but only the intended recipient processes it.
<img width="717" height="323" alt="bus" src="https://github.com/user-attachments/assets/27d3db05-c633-4471-8ea6-df449a44f4a7" />


Mesh topology: network setup where multiple nodes connect directly to several other nodes, creating redundant pathways for data and enhancing reliability.
<img width="665" height="389" alt="mesh" src="https://github.com/user-attachments/assets/bdbc6008-cf3b-4836-b42c-471ea68f1c88" />


Star topology:  network layout where all devices connect to a central hub or switch

<img width="581" height="319" alt="star" src="https://github.com/user-attachments/assets/1347e7a8-a83e-445d-ad2e-752feee229c1" />


Ring topology: network setup where each device is connected to exactly two other devices, forming a single, continuous circular path for data to travel in one direction.
             Data moves from one node to the next, with each node regenerating and passing the signal along until it reaches its destination
 <img width="622" height="369" alt="ring" src="https://github.com/user-attachments/assets/0014c1a7-a7d6-48bc-95d4-c65a999c0538" />

Extended Star topology: network setup where multiple star networks are connected to a central point, such as a switch or hub. It is a hybrid network that expands a basic star topology by connecting other stars to the main star's central device, forming a larger network with multiple connection points
<img width="733" height="392" alt="extended_star" src="https://github.com/user-attachments/assets/450333c8-db70-4aa1-ac4c-297859b2a26e" />

hybrid topology: combines two or more different network topologies to leverage the strengths of each, creating a more efficient, reliable, and flexible network
<img width="935" height="401" alt="hybrid" src="https://github.com/user-attachments/assets/b8d06645-5c09-4980-a0a3-f1183ecf8a7a" />

## IP table

<img width="418" height="178" alt="ip_table" src="https://github.com/user-attachments/assets/fd690252-7cda-4ea2-98c9-8a7502634580" />

## VLAN segmentation plan

<img width="597" height="82" alt="VLAN_PLAN" src="https://github.com/user-attachments/assets/e4e1678e-3efc-41a6-8c4b-5de515c085b6" />

## Configuration Summary

1. Create VLANs by defining VLANs on switches. VLAN 10 for Students, VLAN 20 for Staff, VLAN 30 for IT.
2. Assign specific ports to each VLAN 
3. Configure Trunk Links by setting trunk ports between switches and the router to carry all VLAN traffic.
4. Create subinterfaces on the router for each VLAN.  Each subinterface has a unique IP address that serves as the **gateway** for that VLAN.


## DHCP Server Configuration Notes for dynamic ip adress allocation

1. Connect the DHCP server to the IT VLAN.
2. Configure DHCP Pools by creating a separate IP pool for each VLAN. Each pool should include network address and mask, default gateway, DNS server IP ,address range for         dynamic allocation.  
3. Configure DHCP Relay since the DHCP server is not in the same VLAN as the clients:
  on the router, enable **helper addresses** pointing to the DHCP server IP. This allows DHCP requests from other VLANs to reach the server.
4. Verify DHCP Operation
- Set PCs to **DHCP mode**.  
- Confirm they receive IP addresses from the correct VLAN pool.  
- Ping the default gateway to ensure network connectivity.

## Part 2: Manual IP Reservation Configuration Notes

## Objective
To manually assign static IP addresses to all devices in the network without using DHCP.



##  IP Address Plan

| VLAN | Department| Gateway      | IPs                          | Subnet Mask |
|------|-----------|--------------|------------------------------|---------------|
| 10   | Students  | 192.168.10.1 | 192.168.10.2, 192.168.10.3   | 255.255.255.0 |
| 20   | Staff     | 192.168.20.1 | 192.168.20.2 – 192.168.20.4  | 255.255.255.0 |
| 30   | IT        | 192.168.30.1 | 192.168.30.2 – 192.168.30.10 | 255.255.255.0 |

---

## Configuration Steps

1. Open each PC → Desktop → **IP Configuration**
2. Select **Static**
3. Enter the correct IP address, subnet mask, and gateway according to the table above.
4. Save the configuration.

