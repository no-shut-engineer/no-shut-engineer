# 🔍 OSI Packet Analyser

A Python tool that reads a packet capture (`.pcap`) and shows, packet by packet, which OSI layers and protocols it contains.

I built it alongside my [OSI model lab](https://github.com/no-shut-engineer/novatech-network/tree/main/labs/01-osi-model) to connect theory to real traffic: instead of just reading that "TCP sits at Layer 4", the tool shows it on captured packets.

## Example output

```
                         OSI Layer Breakdown                         
┏━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━┓
┃ Packet ┃ Layer 2            ┃ Layer 3             ┃ Layer 4       ┃
┡━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━┩
│ 1      │ layer 2 (Ethernet) │ layer 3 (IP / ICMP) │ N/A           │
│ 2      │ layer 2 (Ethernet) │ layer 3 (IP)        │ layer 4 (TCP) │
│ 3      │ layer 2 (Ethernet) │ layer 3 (IP)        │ layer 4 (UDP) │
│ 4      │ layer 2 (Ethernet) │ N/A                 │ N/A           │
└────────┴────────────────────┴─────────────────────┴───────────────┘
```

Packet 4 is an ARP frame: it exists only at Layer 2, so it has no IP or transport header.

## How it works

1. Loads the capture with **Scapy** (`rdpcap`)
2. Checks each packet for Ethernet, IP, ICMP, TCP and UDP headers
3. Prints a table with **Rich**

## Run it

```bash
pip install -r requirements.txt
python osi_packet_analyser.py path/to/capture.pcap
```

You can capture your own traffic with Wireshark (*File → Save As → .pcap*).

## What I learned

- How encapsulation looks in a real packet: each layer is a header wrapped around the one above
- ICMP is carried inside IP, so it belongs at Layer 3 rather than Layer 4
- Some traffic, such as ARP, never leaves Layer 2

## Ideas for next version

- [ ] Show source/destination IPs and ports
- [ ] Count packets per protocol
- [ ] Recognise application protocols (HTTP, DNS) by port

---
Part of my [Network Tools](../) collection · Labs: [NovaTech Network](https://github.com/no-shut-engineer/novatech-network)
