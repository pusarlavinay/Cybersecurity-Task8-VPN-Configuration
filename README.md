# Cybersecurity-Task8-VPN-Configuration
# Task 8 – VPN Setup & IP Verification using WireGuard

## 📌 Objective
Securely connect to the internet using a Virtual Private Network (VPN), verify the change in IP address, and document the configuration process using the WireGuard protocol.

---

## 🛠 Tools & Software
- **OS:** Linux (Debian/Ubuntu based)
- **VPN Protocol:** WireGuard
- **VPN Provider:** Any provider supporting WireGuard
- **CLI Tools:** `wireguard`, `wg-quick`, `curl`
- **Verification Sites:**
  - https://whatismyipaddress.com
  - https://dnsleaktest.com

---

## ⚙️ Configuration
```ini
[Interface]
PrivateKey = 0C7S+VUNoyRMBO+XWpCjK1g9dlej/0wIs+24A5oJiFg=
Address = 10.2.0.2/32
DNS = 10.2.0.1

[Peer]
PublicKey = TvxKuL2rnvUxQ4vv48bwU+xyBAabV5yHnedFsP95C2s=
AllowedIPs = 0.0.0.0/0, ::/0
Endpoint = 89.187.170.159:51820




Author :
Pusarla Vinay
