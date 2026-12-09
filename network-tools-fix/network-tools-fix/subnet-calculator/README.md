# 🧮 Subnet Calculator

A Python command-line tool that takes an IPv4 address and prefix length and works out the network address, broadcast address and number of usable hosts.

I built it alongside my [subnetting lab](https://github.com/no-shut-engineer/novatech-network/tree/main/labs/02-subnetting) to check my manual subnetting practice for the CCNA.

## Example

```
Enter in your IP address: 192.168.1.70
Enter in your subnet mask: 26
        IP address Breakdown         
┏━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━┓
┃ Field             ┃ Value         ┃
┡━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━┩
│ IP Address        │ 192.168.1.70  │
│ CIDR              │ 26            │
│ Network Address   │ 192.168.1.64  │
│ Broadcast Address │ 192.168.1.127 │
│ Usable Host       │ 62            │
└───────────────────┴───────────────┘
```

## How it works

- Uses Python's built-in **ipaddress** module to build the network from the address and prefix
- Handles the special cases: a /31 point-to-point link has 2 usable addresses (RFC 3021), and a /32 is a single host
- Displays the results in a table with **Rich**

## Run it

```bash
pip install -r requirements.txt
python subnet_calculator.py
```

## What I learned

- How the prefix length splits an address into network and host bits
- Why the network and broadcast addresses can't be given to hosts
- Edge cases (/31, /32) that a simple "addresses − 2" formula gets wrong

## Ideas for next version

- [ ] Show first and last usable host
- [ ] Show the subnet mask in dotted decimal and binary
- [ ] Split a network into N equal subnets

---
Part of my [Network Tools](../) collection · Labs: [NovaTech Network](https://github.com/no-shut-engineer/novatech-network)
