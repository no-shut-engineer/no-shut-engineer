# 🛠️ Network Tools

Small Python tools I've written to analyse and explain networking concepts while studying for the CCNA.
Each tool is paired with a hands-on lab in my **[NovaTech Network](https://github.com/no-shut-engineer/novatech-network)** repository, so the theory, the lab and the code all connect.

**Author:** Yaaseen Inayat, BSc (Hons) Computer Science, Cyber Security
**Built with:** Python 3 · Scapy · ipaddress · Rich

---

## Tools

| Tool | What it does | Related lab |
|---|---|---|
| [🔍 OSI Packet Analyser](osi-packet-analyser) | Reads a `.pcap` capture and shows which OSI layers and protocols each packet contains | [Lab 01: OSI model](https://github.com/no-shut-engineer/novatech-network/tree/main/labs/01-osi-model) |
| [🧮 Subnet Calculator](subnet-calculator) | Works out network address, broadcast address and usable hosts for any IPv4 address/prefix | [Lab 02: Subnetting](https://github.com/no-shut-engineer/novatech-network/tree/main/labs/02-subnetting) |
| [📡 ARP Scanner](arp-scanner) | Discovers live hosts on a local subnet using ARP requests | Lab 03: ARP *(coming soon)* |

---

## Getting started

```bash
git clone https://github.com/no-shut-engineer/network-tools.git
cd network-tools
pip install -r requirements.txt
```

Then run any tool from its folder, for example:

```bash
python osi-packet-analyser/osi_packet_analyser.py path/to/capture.pcap
python subnet-calculator/subnet_calculator.py
```

> ⚠️ Only scan or capture traffic on networks you own or have permission to test.

## Roadmap

- [ ] Upload ARP Scanner code and write-up
- [ ] Next tool idea: config backup / compliance checker for lab Cisco devices
