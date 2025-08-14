# VirusTotal Analysis Report

## 📁 File Info
- Filename: suspicious.exe
- File inside: N/A
- Hashes:
  - MD5: f1d4cf59c5cfb5e4abfdd570889fdb
  - SHA1: 4854f5ce63c090153308892c3cdfc411979c4b45
  - SHA256: ae2a513b61fbc225d5e37ab22dba754a3d38e49b7bbd442fe39fbab16bbf1

## 🧪 Detection
| Engine              | Detection                          |
|---------------------|------------------------------------|
| AhnLab-V3           | Malware/Win.Kryptik.C5784104       |
| Alibaba             | Trojan:MSIL/Taskun.cfa301e2        |
| AliCloud            | Trojan:MSIL/Egartitgdao.Gen        |
| ALYac               | Trojan.GenericKDZ.112786           |
| Arcabit             | Trojan.Generic.D1B892              |
| Arctic Wolf         | Unsafe                             |
| Avast               | Win32:MalwareX-gen [Pws]           |
| AVG                 | Win32:MalwareX-gen [Pws]           |
| Avira               | TR/AD.SnakeStealer.Izrbr           |
| BitDefender         | Trojan.GenericKDZ.112786           |
| Bkav Pro            | W32.Common.ADB6DAE9                |
| CrowdStrike Falcon  | Win/malicious_confidence_100% (D)  |
| CTX                 | Exe.trojan.msil                    |
| DeepInstinct        | MALICIOUS                          |
| DrWeb               | Trojan.Packed2.49940               |

## 📡 Network Indicators
- Tags: evasion, snake, keylogger, telegram, stealer, smtp

## 📊 Behavioral Summary
- Executable: Win32 EXE (.NET 4.0.30319)
- Sandbox verdict: Malicious activity
- Techniques: Image steganography used for payload embedding
- Possible families: SnakeKeylogger, MassLogger

## 🗣️ Community Insight
- ANY.RUN sandbox confirmed malicious activity
- thor YARA rule matched: `MAL_PE_Image_Steganography_Apr25`
- Detection confidence: High

## 🔐 Public Link
- [VirusTotal Public Scan Link](https://www.virustotal.com/gui/file/ae2a513b61fbc225d5e37ab22dba754a3d38e49b7bbd442fe39fbab16bbf1)

## 🖼️ Screenshots
Below are the screenshots of the scan results from VirusTotal:

![Screenshot 1](image_2025-08-14_152528611.png)
![Screenshot 2](Screenshot 2025-08-14 152026.png)
![Screenshot 3](Screenshot 2025-08-14 152052.png)
