# Clustered Storage Appliance 

## A.I. Authorship Note

This document, in large part, was written by Microsoft Copilot, using hypothetical sales-brochure level searching for details that will align.  

## Proposed Technical Solution:  GlusterFS + Samba + Cockpit

**Best for**: Turning all eight SBCs into a genuine distributed NAS.

This is probably my favorite option for your project.

### GlusterFS

A distributed filesystem that can combine storage from multiple Linux computers into a single logical volume.

It supports replicated volumes and arbiter configurations designed to reduce split-brain problems.

## Proposed architecture

I would divide the system into layers.

### Layer 1:  Distributed storage

Each SBC contributes its ~250 GB SSD.

GlusterFS combines the available storage into one logical filesystem.

Instead of accessing eight separate drives, we get one storage namespace.

### Layer 2:  SMB gateway

One SBC mounts the GlusterFS filesystem and exports it using Samba.

Your Mac connects to Samba, not directly to GlusterFS.

Samba's `vfs_fruit` module provides enhanced compatibility with Apple's SMB clients, including Mac-specific metadata handling.

### Layer 3:  Web administration

Install **Cockpit** with the **45Drives** file-sharing plugin.

This provides browser-based management of Samba shares and related settings.

The plugin includes macOS share optimization, user access configuration, and share management.

### Layer 4:  Fast Backplane for Cluster Nodes

Node-to-node communication will happen over ethernet.  The SBC devices in use (NanoPC-T4 with RockChip RK3399 CPU; 4GB RAM; 1GB native ethernet; M.2 M-Key PCIe x4 socket, compatible with PCIe 2.1 and with dual operation mode, over PCIe nvme controller) have a 1GbE connection available.  The communication from the cluster out to rest-of-network is less critical, since it will all be served by the home Router.  

I have a QNAP switch (QSW-1208-8C), with 8 ports in RJ45/SFP+ combination configuration, plus 4 SFP+ only ports.

The switch herself offers:

| Feature | Specification |
|-----|-----|
| Switch type | Unmanaged | 
| RJ45/SFP+ combo ports | 8 | 
| Dedicated SFP+ ports | 4 | 
| RJ45 speeds | 100M/1G/2.5G/5G/10G | 
| SFP+ speeds | 1G/10G | 
| Switching capacity | 240Gbps | 
| Nonblocking throughput | 120Gbps | 

The blocking factor here is the need for a compatible SFP copper adapter to connect a 1GbE Cat7 cable from the QNAP switch to uplink to the home router.  Finding a suitable adapter is complicated, due to interoperability for electrical and compute factors.

QNAP explicitly states that the switch's SFP+ ports are backward compatible with 1Gbps SFP modules.

I've reached out to QNAP support to find a suitable adapter that has been certified, or at least tested.

In the meantime, for development and configuration, I have 3 - 5-port Netgear Gigabit switches, arranged in a sort of pyramid.  One switch has nodes 1-4, another switch has nodes 5-8, and the third switch has only the two switches, plus an uplink to the home router.  Cluster communication then is sort of isolated to a switch-of-switches, rather than needing the home router to manage all the connections to each node.

## What the system would look like

| Devices | Operational Goals |
|--------|------------------|
| Nodes 1–8 |  GlusterFS storage servers |
| Node 1 | Also operates as the Samba gateway |
| Node 1 | Hosts the Cockpit web interface |
| MacBook Air | Connects to Node 1 through SMB |

The browser interface would handle gateway administration, while GlusterFS cluster management would initially remain command-line or Ansible-driven.

That last distinction is important.  Cockpit's file-sharing plugin is not a complete GlusterFS management console.

## Redundancy options

We could configure four replicated pairs:

| Replica group | Nodes | Approximate capacity |
|---------------|-------|----------------------| 
| A | 1 and 2 | 256 GB |
| B | 3 and 4 | 256 GB |
| C | 5 and 6 | 256 GB |
| D | 7 and 8 | 256 GB |
| Total | 8 nodes | 1 TB |

This would create a distributed-replicated filesystem.

However, two-node replication has an important weakness:  split-brain scenarios.

GlusterFS documentation explicitly discusses this risk and recommends quorum-based configurations, including arbiter volumes, to address it.

I would therefore treat four replicated pairs as a learning configuration, not my first choice for irreplaceable files.

A more conservative approach would be to use two three-node replica groups, with the remaining nodes assigned other roles.

That would provide approximately 512 GB of replicated storage, with three copies of the data in each group.

Not a tremendous amount of capacity, but a genuinely interesting fault-tolerant storage system.

My assessment: This gives the eight-node cluster a real purpose and makes good use of your Ansible experience.

## Open Goals

- Ansible configs for:
  - GlusterFS
  - Samba
  - Cockpit
  - configs for all of above
- Suitable SFP adapter for QNAP network switch to uplink to home router network (see "Fast Backplane" section above)

