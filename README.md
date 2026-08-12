# ARP Spoofer (Lab Use Only)

A simple Python script using Scapy to demonstrate ARP spoofing / MITM between two hosts on an isolated lab network (e.g. VMware VMs).

## Requirements
- Python 3
- `scapy` (`pip install scapy`)
- Root/Administrator privileges (required to send raw packets)

## Usage
```bash
sudo python3 arp_spoof.py
```
You will be prompted for the **target IP** and the **gateway IP**.

Enable IP forwarding so traffic keeps flowing through your machine:
```bash
echo 1 > /proc/sys/net/ipv4/ip_forward
```

Press `Ctrl+C` to stop. The script will automatically send correct ARP replies to restore the target's and gateway's ARP tables before exiting.

## Disclaimer
For educational use in a controlled lab environment only. Do not use on networks or devices you don't own or have explicit permission to test.