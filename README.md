# Enterprise Network Configuration and Routing

**Cisco Packet Tracer · Chennai and Coimbatore · Arunkumar N**

I built a two-branch network for 12 PCs across six departments. Both offices share an internal web portal hosted in Chennai. An extended access control list (ACL) limits which departments can reach Finance while keeping the portal available across branches.

The lab starts with static routes and then moves to single-area OSPF. The final design uses one Cisco 2911 router and one Cisco 2960 switch at each branch, plus a Server-PT device for DNS and HTTP.

## Network topology

```mermaid
flowchart TD
    R0["Chennai router"] <-->|"G0/1 · 10.0.0.0/30 · OSPF area 0"| R1["Coimbatore router"]
    R0 ---|"802.1Q trunk"| S0["Chennai switch"]
    R1 ---|"802.1Q trunk"| S1["Coimbatore switch"]
    S0 --- C["HR 10 · Finance 20 · IT 30"]
    S0 --- DNS["DNS and HTTP · VLAN 30"]
    S1 --- K["Sales 40 · Admin 50 · Support 60"]
```

Each router uses one subinterface per VLAN on G0/0. The subinterface is the default gateway for that department. Traffic between branches crosses the routed WAN link.

## Addressing and switch ports

| Branch | Department | VLAN | Subnet | Gateway | PCs | Access ports |
|---|---|---:|---|---|---|---|
| Chennai | HR | 10 | 172.16.10.0/24 | 172.16.10.1 | PC0–1 | Fa0/1–2 |
| Chennai | Finance | 20 | 172.16.20.0/24 | 172.16.20.1 | PC2–3 | Fa0/3–4 |
| Chennai | IT | 30 | 172.16.30.0/24 | 172.16.30.1 | PC4–5 | Fa0/5–6 |
| Coimbatore | Sales | 40 | 192.168.40.0/24 | 192.168.40.1 | PC6–7 | Fa0/1–2 |
| Coimbatore | Admin | 50 | 192.168.50.0/24 | 192.168.50.1 | PC8–9 | Fa0/3–4 |
| Coimbatore | Support | 60 | 192.168.60.0/24 | 192.168.60.1 | PC10–11 | Fa0/5–6 |

| Link | Endpoint A | Endpoint B |
|---|---|---|
| Chennai trunk | Switch0 Fa0/8 | Router0 G0/0 |
| Coimbatore trunk | Switch1 Fa0/7 | Router1 G0/0 |
| WAN | Router0 G0/1 · 10.0.0.1/30 | Router1 G0/1 · 10.0.0.2/30 |
| Server access | Switch0 Fa0/7 · VLAN 30 | Server0 Fa0 · 172.16.30.10/24 |

## Rebuild the lab

The configuration files are staged instructions for a fresh Packet Tracer topology. Follow each stage on **both routers** before advancing. Lines beginning with `!` explain when to pause and test.

1. **Cable the devices.** Use copper straight-through cables for the access and trunk links and a copper crossover cable between routers.
2. **Create the VLANs.** Follow the [Chennai switch](configurations/Chennai-Switch.txt) and [Coimbatore switch](configurations/Coimbatore-Switch.txt) files. Each trunk carries the three local VLANs.
3. **Configure routing.** Open the [Chennai router](configurations/Chennai-Router.txt) and [Coimbatore router](configurations/Coimbatore-Router.txt) files. Configure the gateways and WAN, then ping the opposite WAN address. Add the temporary static routes and test a remote gateway.
4. **Migrate to OSPF.** Enable area 0 on both routers. Wait for a `FULL` neighbor relationship before removing the static routes. For the same prefix, a default static route has a lower administrative distance than OSPF (1 versus 110). After removal, expect three remote routes marked `O` on each router.
5. **Enable DHCP and the portal.** Each router serves its own three VLANs. Addresses .1 through .10 are reserved in every subnet. Select DHCP on all PCs. Follow [Server0 setup and HTML](configurations/Server0.txt) to configure static addressing, DNS and HTTP. Open `http://www.cloudharbor.test` inside Packet Tracer from both offices.
6. **Apply ACL 100** outbound on Chennai G0/0.20. Test the policy below, save each IOS configuration with `copy running-config startup-config`, then save the Packet Tracer project.

## Finance access policy

Run `ipconfig` on PC2 and use its current Finance IP as the ping target. A ping to the router's gateway address does not test forwarding out of the Finance subinterface.

| Source | Expected result | ACL entry | Recorded packet matches |
|---|---|---:|---:|
| HR · PC0 | Blocked | 10 | 8 |
| Sales · PC6 | Blocked | 20 | 8 |
| Support · PC10 | Blocked | 30 | 4 |
| IT · PC4 and Admin · PC8 | Allowed | 40 | 8 combined across all permitted traffic |

The captured output of `show access-lists` showed **20 denied packets and 8 permitted packets**. Entry 40 permits all remaining IPv4 traffic. Its counter alone cannot confirm which individual PCs succeeded. Repeat each test separately and check the counter changes.

**Policy limitation:** ACL 100 is stateless. It also blocks reply packets from HR, Sales and Support to Finance, even when a Finance user initiated the connection.

## Verification checklist

| Where | Command or test | Expected result |
|---|---|---|
| Switches | `show vlan brief` and `show interfaces trunk` | Correct access ports and three local VLANs on the trunk |
| Routers | `show ip interface brief` | WAN and VLAN subinterfaces are up/up |
| Routers | `show ip ospf neighbor` and `show ip route` | One FULL neighbor and three remote OSPF networks per branch |
| Routers | `show ip dhcp binding` | Six active PC leases per branch after all clients request addresses |
| PC0 and PC6 | `nslookup www.cloudharbor.test` | DNS returns 172.16.30.10 |
| PC in each VLAN | Open the portal in Desktop > Web Browser | Employee portal loads |
| Chennai router | `show ip interface gigabitEthernet 0/0.20` and `show access-lists` | ACL 100 is outbound and matching rules increment |

## Troubleshooting notes

During static routing tests, the WAN ping succeeded even though Chennai had routes for `192.16.x.0/24` instead of the Coimbatore networks under `192.168.x.0/24`. Correcting the destination prefixes restored the intended route entries. A successful WAN ping verifies the next hop. Testing between PCs also checks departmental routes, gateways and the return path.

The two branches share one WAN link. OSPF has no alternate path if that link fails.
