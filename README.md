# Advanced-Compute-Forensics-Labs
A hands-on collection of forensic investigations covering **data hiding &amp; crypto, password recovery, network exploit traffic, IDS rule hits, Windows event logs, and evidence imaging/analysis**. Each lab follows real investigation workflows with industry tools (Steghide, fcrackzip, Volatility/Plaso, Snort, Wireshark, Event Viewer, FTK/Imager).


## 📚 Included Labs
- **Cryptography & Steganography** — Append/encode data in images, spectrogram stego, and Steghide with brute-force recovery; use `strings`, `foremost`, `fcrackzip`, spectrology, and Steghide brute tools. :contentReference[oaicite:0]{index=0}
- **Password Cracking with PRTK** — Run dictionary/known-plaintext attacks on ZIP/Office files and crack Windows accounts using SAM+SYSTEM hives. :contentReference[oaicite:1]{index=1}
- **Analyze Malicious Network Traffic** — Wireshark workflow on FlashPack EK: HTTP redirects, malicious JS iframe, SWF (`CWS`) payload delivery, and host role mapping. :contentReference[oaicite:2]{index=2}
- **Using Snort & Wireshark** — Generate Snort alerts from a PCAP, confirm plaintext FTP/Telnet/SMB creds via Wireshark “Follow TCP Stream,” and save evidence artifacts. :contentReference[oaicite:3]{index=3}
- **Windows Event Logs** — Event Viewer triage, custom views for critical IDs (e.g., 4624 logon; 6005/6006 service start/stop), and importing saved `.evt` from images. :contentReference[oaicite:4]{index=4}
- **FTK Analysis & Reporting** — Create/mount E01 images, memory capture, custom-content (AD-encrypted) images, export PSTs, and investigate a real case image. :contentReference[oaicite:5]{index=5}


## 🧰 Tooling Highlights
- **Disk/Casework:** FTK Imager / FTK, E01 handling and custom content images. :contentReference[oaicite:6]{index=6}
- **Network:** Wireshark + Snort rules/alerts, exploit-kit traffic patterns. :contentReference[oaicite:7]{index=7} :contentReference[oaicite:8]{index=8}
- **Host Artifacts:** Windows Event Viewer triage & key IDs. :contentReference[oaicite:9]{index=9}
- **Stego/Crypto:** Steghide, spectrogram stego, `strings`, `foremost`, `fcrackzip`. :contentReference[oaicite:10]{index=10}
- **Password Recovery:** AccessData PRTK for archives/Office & Windows hashes. :contentReference[oaicite:11]{index=11}

## ✅ Learning Outcomes
- Detect and **extract hidden data** in multimedia and break weak protections. :contentReference[oaicite:12]{index=12}
- **Crack passwords** for archives/Office and Windows accounts with proper evidence handling. :contentReference[oaicite:13]{index=13}
- Reconstruct **exploit chains** from PCAPs (redirects → payload). :contentReference[oaicite:14]{index=14}
- Correlate **IDS alerts** with packet contents and save evidentiary streams. :contentReference[oaicite:15]{index=15}
- Build **event log** timelines with targeted IDs for triage. :contentReference[oaicite:16]{index=16}
- Perform **imaging & analysis** tasks and document findings defensibly. :contentReference[oaicite:17]{index=17}
