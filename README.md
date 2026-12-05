# Sandpiper Financial Services — Segmented Perimeter Firewall Architecture

## 1. Network Architecture & Security Zones
The network is segmented into three isolated Layer 3 security zones controlled by a Cisco ASA 5506-X firewall (`ASA0`) using stateful inspection, least-privilege ACLs, and Network Address Translation (NAT):

* **Inside Zone (Security Level 100):** `10.30.0.0/24` — Internal hosts (`Inside-PC1`, `Inside-PC2`, `Inside-PC3`), `Internal App Server`, `Management PC`, and `Inside-Switch` (2960-24TT).
* **DMZ Zone (Security Level 50):** `10.30.10.0/24` — Public-facing `Web Server`, `Mail Server`, and `DMZ-Switch` (2960-24TT).
* **Outside Zone (Security Level 0):** `203.0.113.0/24` — Simulated external internet via `Edge Router` (ISR4331), `Internet Router` (ISR4331), and `Outside PC`.

## 2. IP Addressing & NAT Table

| Device / Network | IP Address / Subnet | Purpose |
| :--- | :--- | :--- |
| **Inside Network** | `10.30.0.0/24` | Internal hosts and management |
| **DMZ Network** | `10.30.10.0/24` | Web and mail servers |
| **Outside Network** | `203.0.113.0/24` | Simulated external network |
| **Published Web Service (NAT)** | `198.51.100.10` -> `10.30.10.10` | Public-facing web address (HTTP) |
| **Published Mail Service (NAT)** | `198.51.100.11` -> `10.30.10.11` | Public-facing mail address |

## 3. Verified Security Policy Matrix

| Test ID | Traffic Flow | Expected & Observed Result |
| :--- | :--- | :--- |
| **T-03** | Inside -> DMZ Web (HTTP) | **PASS** — Authorized internal web access permitted |
| **T-07** | Outside -> DMZ Web (`198.51.100.10`, HTTP) | **PASS** — External NAT publication working |
| **T-08** | DMZ -> Inside (ICMP) | **BLOCKED (Timed out)** — DMZ containment enforced |
| **FW-017** | Inside -> DMZ Mail (ICMP) | **BLOCKED (Timed out)** — Least-privilege policy enforced |
| **T-09** | Outside -> Inside (ICMP) | **BLOCKED (Timed out)** — Internal network protected |
| **T-10** | Outside -> Published Web (`198.51.100.10`, ICMP) | **BLOCKED (Timed out)** — Unauthorized protocols dropped |
