Cybersecurity Researcher | Blue Team & Detection Engineering

I design and develop custom defensive tools focused on Security Operations Center (SOC) monitoring, log analysis, and threat detection. My work emphasizes practical detection engineering using PowerShell and C#, with a focus on Windows telemetry (Sysmon, Security Event Logs), anomaly detection, and lightweight SOC prototypes.

**Research & Technical Focus**
- Detection Engineering and SOC automation
- Windows event log analysis and correlation
- Memory forensics and behavioral detection
- Custom Blue Team tooling (PowerShell, C#)

**Selected Projects**
- TRS4R3N-EventViewer — Real-time PowerShell-based SOC monitoring prototype (Sysmon + Security logs, anomaly detection)
- TRS4R3N-SOC-Monitor — Automated log analysis and threat detection tool
- TRS4R3N SpectreEye — Memory analysis tool using direct syscalls
- 
# Incident Response & Threat Hunting Reports

Professional case studies and incident response reports prepared by Serhan Kırca.

## IR-2026-0415 — Adware/C2 Infrastructure Destruction

**Date:** 15 April 2026  
**TLP:** CLEAR  
**Focus:** Local persistence via LOLBins (Opera.exe), Registry Run keys, C2 communication over Cloudflare

### Key Findings
- Persistence through HKCU Run keys using `explorer.exe`
- Abuse of legitimate Opera.exe process (LOLBins)
- C2 domains: demotrix.org, rel-s.com

### Techniques Covered
- Registry analysis
- Process and command-line analysis
- Network forensics (Wireshark)
- MITRE ATT&CK mapping
- Containment & eradication steps

[Download Full Report (PDF)](./IR-2026-0415_Adware_C2.pdf)
**Links**
- LinkedIn: https://www.linkedin.com/in/serhankirca
- Medium: https://medium.com/@serhankirca
- YouTube: https://www.youtube.com/@SerhanKırca
