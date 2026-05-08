# Firewall ACL Configuration & Network Segmentation

## Objectives

- Design a segmented network with multiple departments
- Write and apply extended named ACLs on a Cisco router
- Enforce guest network isolation from internal resources
- Test and validate firewall rules using ping and traceroute
- Understand inbound vs. outbound traffic filtering
- Explore ACL rule ordering and top-down matching logic

### Skills Learned

- Extended named ACL configuration on Cisco IOS
- Inbound traffic filtering on router interfaces
- Network segmentation and guest isolation
- ACL rule ordering and implicit deny behavior
- Firewall policy design and validation
- Connectivity testing to confirm rule enforcement

### Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI
- Cisco Router
- Layer 2 Switches
- Windows-based PC/Laptop end devices

# Network Topology

<img width="2124" height="1132" alt="Screenshot 2026-05-07 235846" src="https://github.com/user-attachments/assets/3810f797-424e-4e4c-ad17-0a429df1c287" />

*Ref 1: Network topology showing router, two switches, department PCs, and internal server — configured in Cisco Packet Tracer.*

# Network Design

| Segment | Subnet | Purpose |
|--------|--------|---------|
| IT Department | 192.168.10.0/24 | Internal staff — full network access |
| Guest Network | 192.168.20.0/24 | Restricted — no access to internal resources |
| Internal Server | 192.168.10.100 | Simulated internal file/resource server |

## Steps

### Step 1 — Build the Topology

The network was built in Cisco Packet Tracer with one router, two switches (one per department), 2 PCs per switch, and one internal server. Each department was assigned its own subnet to enable segmentation.

<img width="2201" height="1154" alt="Screenshot 2026-05-07 231937" src="https://github.com/user-attachments/assets/22c336a9-6a25-4b46-8947-046d4adc6a54" />

*Ref 2: Full topology overview showing device placement and connections.*

### Step 2 — Configure Router Interfaces & Verify Routing

IP addresses were assigned to each router interface and brought up with `no shutdown`. Default gateways were manually configured on all end devices. Full connectivity was verified with ping between all hosts before any ACL rules were applied.

Example configuration:

```bash
interface FastEthernet0/0
 ip address 192.168.20.1 255.255.255.0
 no shutdown

interface FastEthernet0/1
 ip address 192.168.10.1 255.255.255.0
 no shutdown
```

<img width="1097" height="173" alt="Screenshot 2026-05-07 232126" src="https://github.com/user-attachments/assets/a1fc8e65-8424-4f2a-972b-cfb7aaeb6812" />

*Ref 3: Router interface configuration showing IP assignments.*

### Step 3 — Write the ACL Policy

An extended ACL (`GUEST_RESTRICT`) was created to enforce the guest isolation policy. Rules were ordered to deny guest access to internal resources first, then permit all remaining traffic. The ACL was applied inbound on the Guest-facing interface, so rules are evaluated as traffic enters the router.

Example configuration:

```bash
ip access-list extended GUEST_RESTRICT
 deny ip 192.168.20.0 0.0.0.255 host 192.168.10.100
 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
 permit ip any any

interface GigabitEthernet0/1
 ip access-group GUEST_RESTRICT in
```

<img width="729" height="649" alt="Screenshot 2026-05-07 235203" src="https://github.com/user-attachments/assets/d0b2c566-2b44-48b5-8382-7f234a16b0bb" />

*Ref 4: ACL configuration and interface application in router CLI.*

### Step 3.1 — Troubleshooting: ACL Not Enforcing
 
During initial testing, Guest traffic was reaching internal resources despite the ACL being configured. Two issues were identified and resolved:
 
**Issue 1 — Typo in access-group name**
The ACL was named `GUEST_RESTRICT` but applied to the interface as `GUEST-RESTICT` (missing a letter, wrong delimiter). Because the names didn't match, the ACL was never actually applied. Fixed by removing the incorrect entry and reapplying with the correct name:
 
```bash
interface FastEthernet0/0
 no ip access-group GUEST-RESTICT in
 no ip access-group GUEST_RESTRICT in
 ip access-group GUEST_RESTRICT in
```
 
**Issue 2 — Incorrect rule ordering**
The second deny rule (blocking Guest → IT subnet) was placed after the `permit ip any any` line. Since ACLs process top-down and stop at the first match, Guest traffic was hitting the permit rule before reaching the deny. The ACL was deleted and rewritten with both deny rules above the permit:
 
```bash
no ip access-list extended GUEST_RESTRICT
 
ip access-list extended GUEST_RESTRICT
 deny ip 192.168.20.0 0.0.0.255 host 192.168.10.100
 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
 permit ip any any
```

### Step 4 — Test Guest Restrictions

Connectivity tests were performed from Guest PCs to confirm the ACL rules were enforced correctly.

Tests performed:
- Guest PC → Internal Server (192.168.10.100)
- Guest PC → IT PC

Both tests confirmed that Guest traffic is dropped at the router before reaching internal resources.

<img width="788" height="338" alt="Screenshot 2026-05-07 233515" src="https://github.com/user-attachments/assets/71fadc0c-f362-4668-a743-decdbf19e200" />

*Ref 5: Failed ping from Guest PC to internal server.*

<img width="798" height="339" alt="Screenshot 2026-05-07 235346" src="https://github.com/user-attachments/assets/c09e8481-defb-407e-b445-944514226e0c" />

*Ref 6: Failed ping from Guest PC to IT PC.*

### Step 5 — Verify IT Access Is Unaffected

Connectivity tests were performed from IT PCs to confirm full access was retained after the ACL was applied.

Tests performed:
- IT PC → Internal Server
- IT PC → Guest PC

Results confirmed that the ACL only restricts Guest traffic. IT devices retain full network access because the ACL is applied exclusively to the Guest-facing interface.

<img width="783" height="441" alt="Screenshot 2026-05-07 235443" src="https://github.com/user-attachments/assets/ee2a559f-2d77-4f20-a8f3-95f36fe54cd0" />

*Ref 7: Successful ping from IT PC to internal server.*

## Findings

### ACL Rule Ordering
ACLs are processed top-down and stop at the first match. Placing the most specific deny rules at the top ensures guest traffic is blocked before the broad permit rule is reached. All ACLs also end with an implicit deny-all, meaning any traffic not explicitly permitted is dropped.

### Guest Network Isolation
The Guest subnet was successfully isolated from the IT subnet and internal server. Guest devices retain internet-bound connectivity (permitted by the final rule) but cannot reach any internal resources.

### Inbound Filtering
Applying the ACL inbound on the Guest-facing interface is more efficient than outbound filtering — traffic is evaluated and dropped before the router processes it further, reducing unnecessary load.

### Connectivity Testing
Ping tests confirmed that deny rules functioned as expected for Guest traffic and that IT access remained fully intact after policy enforcement.

## Security Relevance

Guest network isolation is one of the most common firewall policies in enterprise environments. Separating guest and internal traffic limits lateral movement opportunities — if a guest device is compromised, the attacker cannot reach internal servers or workstations. Understanding how ACLs enforce traffic segmentation is directly relevant to SOC work, where analysts need to know how traffic *should* flow in order to identify when something anomalous is happening.

## Conclusion

This lab provided hands-on experience designing and implementing a firewall policy using Cisco extended ACLs. The lab demonstrated how rule ordering, interface-level application, and network segmentation work together to enforce access control between departments — simulating a real-world guest isolation policy in a small enterprise network.
