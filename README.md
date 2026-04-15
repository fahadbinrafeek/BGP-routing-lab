# BGP-routing-lab
BGP routing lab implemented in Cisco Packet Tracer demonstrating route exchange between different autonomous systems.


# BGP Routing Lab

## Overview
This lab demonstrates the configuration and operation of BGP (Border Gateway Protocol) in Cisco Packet Tracer.

## Objectives
- Configure eBGP between routers in different autonomous systems
- Establish neighbor relationships
- Advertise networks between ASes
- Verify routing and connectivity

## Topology
- Multiple routers in different Autonomous Systems (e.g., AS 65001, AS 65002)
- Inter-AS connections using eBGP

## Configuration Highlights
- BGP Autonomous System Numbers configured
- Neighbor statements for peering
- Network advertisement using BGP

## Verification Commands
- show ip bgp
- show ip bgp summary
- show ip route

## Testing
- Successful ping between networks in different ASes
- Routes learned via BGP in routing table
