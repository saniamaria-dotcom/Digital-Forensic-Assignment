# Villain Framework Reverse Shell Report

## ⚙️ Setup Info
- Payload: `windows/reverse_tcp/powershell`
- LHOST: 172.20.10.11
- LPORT: 4444

## 🔁 Payload Delivery Method
- Executed the payload on the target VM using the Villain Framework. The reverse TCP Powershell payload connected back to the attacker's machine, establishing a remote shell for enumeration.

## 🖥️ Captured Info
- Hostname: SANIA MARIA
- IP Address: 172.20.10.11
- User: SANIA MARIA

## 🔎 Enumeration Performed
```powershell
whoami
ipconfig
systeminfo
