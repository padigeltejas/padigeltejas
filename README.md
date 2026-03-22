<!-- Header -->
<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=28&duration=3000&pause=1000&color=00D4FF&center=true&vCenter=true&width=600&lines=Hey+%F0%9F%91%8B+I'm+Tejas+Padigel;Security+Engineer+%2B+Rust+Developer;Building+SNF+Labs+%F0%9F%94%AC" alt="Typing SVG" />

<br/>

[![X](https://img.shields.io/badge/@snf__labs-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/snf_labs)
[![LinkedIn](https://img.shields.io/badge/SNF_Labs-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/company/snflabs/)
[![Instagram](https://img.shields.io/badge/@snf__labs-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/snf_labs)
[![Email](https://img.shields.io/badge/snflabs.io@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:snflabs.io@gmail.com)

</div>

---

## 🔬 What I'm Building

<table>
<tr>
<td width="60%">

### SNF-Core — Passive Network Forensics Engine

A deterministic, offline-first packet analysis engine written in Rust.
Built for environments where cloud tools aren't an option.

```
$ snf-core --forensic --pcap-file capture.pcap

  IOC hits       : 23   ← Emotet C2 IPs matched
  Threat matches : 52   ← malicious JA3/JA4 fingerprints
  Parse errors   : 0
```

**Air-gap safe. Zero cloud. Zero network calls.**

[![GitHub](https://img.shields.io/badge/padigeltejas%2Fsnf--core-161b22?style=for-the-badge&logo=github&logoColor=00d4ff)](https://github.com/padigeltejas/snf-core)
[![License](https://img.shields.io/badge/Apache_2.0-00d4ff?style=for-the-badge)](https://github.com/padigeltejas/snf-core/blob/main/LICENSE)
[![Rust](https://img.shields.io/badge/Rust-orange?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org)

</td>
<td width="40%">

**What it detects — fully offline:**

🛡️ JA3/JA4 TLS fingerprinting  
🎯 Offline IOC matching  
🔍 Threat actor attribution  
📡 18 protocol analyzers  
🏭 ICS/SCADA: Modbus, DNP3, S7comm  
🧬 Beacon detection + DGA scoring  
🌐 DNS tunneling detection  
📊 Deterministic NDJSON output  

**Same PCAP → SHA-256 identical output. Always.**

</td>
</tr>
</table>

---

## 🚧 Currently Building

| Phase | Feature | Status |
|-------|---------|--------|
| ✅ 19 | Offline Threat Intel — IOC matching, JA3/JA4 threat actor attribution | **DONE** |
| 🔨 20 | PCAP Redaction Engine — anonymize IPs/MACs for safe PCAP sharing | **IN PROGRESS** |
| 📋 21 | Hardware Fingerprinting — passive OS/device detection from TTL, TCP window | **PLANNED** |
| 📋 22 | Multi-PCAP Correlation — track persistent threat actors across captures | **PLANNED** |
| 📋 23 | Query Extension — `show flows where bytes > 1MB` on stored sessions | **PLANNED** |
| 📋 24 | SIEM Export — Splunk/Elastic/CEF file-based export | **PLANNED** |

---

## 🧰 Tech Stack

<div align="center">

![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=orange)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white)

</div>

**Core:** Rust · pcap · etherparse · md5 · sha2 · serde  
**Domains:** Network forensics · Threat intelligence · ICS/SCADA security · TLS fingerprinting  
**Platforms:** RHEL 9 · Windows 11 · Cross-platform deterministic builds  

---

## 📊 GitHub Stats

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=padigeltejas&show_icons=true&theme=dark&bg_color=0d1117&border_color=00d4ff&icon_color=00ff88&title_color=00d4ff&text_color=cccccc" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=padigeltejas&layout=compact&theme=dark&bg_color=0d1117&border_color=00d4ff&title_color=00d4ff&text_color=cccccc" />

</div>

<div align="center">

[![GitHub Streak](https://streak-stats.demolab.com?user=padigeltejas&theme=dark&background=0d1117&border=00d4ff&stroke=00d4ff&ring=00ff88&fire=00ff88&currStreakNum=ffffff&sideNums=ffffff&currStreakLabel=00d4ff&sideLabels=00d4ff&dates=888888)](https://git.io/streak-stats)

</div>

---

## 🏢 SNF Labs

> Building the commercial edition of SNF — advanced threat detection, behavioral analysis,
> graph engine, timeline reconstruction, and SIEM integration.
> Open core model: SNF-Core is free forever. Pro edition coming soon.

[![SNF Labs](https://img.shields.io/badge/SNF_Labs-snflabsio-161b22?style=for-the-badge&logo=github&logoColor=00d4ff)](https://github.com/snflabsio)
[![SNF Core](https://img.shields.io/badge/SNF--Core-v1.0.0-00d4ff?style=for-the-badge)](https://github.com/padigeltejas/snf-core/releases/tag/v1.0.0)

---

<div align="center">

*If you work in network security, DFIR, or ICS/OT — SNF-Core might be useful to you.*  
*Star the repo if it is* ⭐

</div>
