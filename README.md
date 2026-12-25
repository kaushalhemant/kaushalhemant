# Hemant Kaushal

**Cybersecurity engineer focused on detection engineering, SOC operations, and application security.**

I build tools that turn raw telemetry into clear security decisions. My work covers SIGMA-based threat detection, SIEM query generation, forensic evidence export, Android application security review, and security dashboards.

Open to SOC analyst, detection engineering, and application security roles.

---

## Featured projects

### [SOC Telemetry Detection Lab](https://github.com/kaushalhemant/soc-telemetry-detection-lab) · [Live dashboard](https://soc-telemetry-detection-lab.vercel.app)

Real-time detection engineering lab that evaluates host, network, and proxy telemetry against SIGMA YAML rules.

- Single-event matching plus stateful sliding-window correlation for multi-stage attacks
- 16 SIGMA rules covering brute force, privilege escalation, lateral movement, LSASS access, Kerberoasting, DNS tunnelling, and more, mapped to MITRE ATT&CK
- Detection metrics (precision, recall, false positive rate, MTTD) measured against ground-truth scenarios
- Exports to Splunk SPL and Elastic KQL, MITRE ATT&CK Navigator layers, Wireshark PCAP, and Burp Suite requests
- Windows Sysmon ingest, alert triage workflow, FastAPI backend, Docker, automated tests

`Python` · `FastAPI` · `SIGMA` · `MITRE ATT&CK` · `Sysmon` · `Wireshark` · `Burp Suite`

### [CyberGuard](https://github.com/kaushalhemant/cyberguard) · [Live app](https://cyberguard-omega.vercel.app)

Breach intelligence and threat monitoring platform for real-time risk assessment, asset monitoring, and threat intelligence aggregation.

`Next.js` · `TypeScript` · `Supabase`

### [Android Security Research Lab](https://github.com/kaushalhemant/android-security-research-lab)

Python tooling for Android security assessment: normalising MobSF findings, reviewing results, and generating assessment reports.

`Python` · `MobSF` · `AppSec`

### [Quant Feed Handler](https://github.com/kaushalhemant/Quant-Feed-Handler) · [Live web demo](https://quant-feed-handler.vercel.app/web/index.html)

Low-latency market data feed handler and Level 2 limit order book engine in C++, built for high-throughput trading systems with cache-aware data structures.

`C++` · `Low latency` · `Order book`

---

## Skills

**Detection and security operations**  
SIGMA rule authoring, MITRE ATT&CK mapping, SIEM query translation (Splunk SPL, Elastic KQL), log and telemetry analysis, alert triage, Wireshark, Burp Suite, MobSF

**Engineering**  
Python, FastAPI, C++, TypeScript, Next.js, React, Supabase, Docker, Linux, Git

---

## Contact

[LinkedIn](https://www.linkedin.com/in/hemant-kaushal) · [Email](mailto:hemuh877@gmail.com)
