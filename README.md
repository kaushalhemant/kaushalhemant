# Hemant Kaushal

**Cybersecurity student (B.Tech) · Detection engineering · SOC operations · Application security**

I build security tools and test them against real attack data. My work covers SIGMA threat detection, SIEM query translation, breach intelligence, and Android security review.

**Open to:** SOC Analyst, Detection Engineering, and Application Security roles and internships.

[LinkedIn](https://www.linkedin.com/in/hemant-kaushal) · [Email](mailto:hemuh877@gmail.com)

---

## Featured projects

### SOC Telemetry Detection Lab · [Code](https://github.com/kaushalhemant/soc-telemetry-detection-lab) · [Live dashboard](https://soc-telemetry-detection-lab.vercel.app)

A detection lab that checks live host, network, and proxy logs against 16 SIGMA rules.

- Finds single suspicious events and multi-step attacks (brute force, privilege escalation, lateral movement, DNS tunneling) with time-window correlation.
- Maps each detection to MITRE ATT&CK and generates Splunk SPL and Elastic KQL queries.
- Measures detection quality with a ground-truth test suite: precision, recall, false positive rate, and MTTD.
- Exports real PCAP files for Wireshark and imports Burp Suite XML history.
- Automated tests cover rule matching, metrics, and exporters.

`Python` · `FastAPI` · `SIGMA` · `MITRE ATT&CK` · `Docker`

### CyberGuard · [Code](https://github.com/kaushalhemant/cyberguard) · [Live app](https://cyberguard-omega.vercel.app)

A breach intelligence and threat monitoring platform for checking real exposure.

- Email breach checks, CVE lookup through NIST NVD, URL and domain scanning, and malware hash lookup through VirusTotal.
- SSRF protection that blocks private IP ranges, localhost, and cloud metadata addresses.
- Risk scoring, incident management, PDF reports, and a Supabase schema with row-level security.
- Runs in demo mode without paid API keys.

`TypeScript` · `React` · `Express` · `Supabase`

### Android Security Research Lab · [Code](https://github.com/kaushalhemant/android-security-research-lab)

Python tooling for Android security reviews.

- Normalizes MobSF scan findings and generates assessment reports.

`Python` · `MobSF` · `AppSec`

---

## Also on GitHub

| Project | What it is | Stack |
| --- | --- | --- |
| [Quant Feed Handler](https://github.com/kaushalhemant/Quant-Feed-Handler) | Low-latency market data feed handler and Level 2 order book engine | C++ |
| [PayLoop](https://github.com/kaushalhemant/payloop) | Late-invoice recovery tool for freelancers and agencies | Next.js, TypeScript, Stripe |
| [Movie Ticket Booking](https://github.com/kaushalhemant/System-design-) | Backend system design practice project | C++ |

---

## Skills

**Detection and SOC:** SIGMA rule authoring, MITRE ATT&CK mapping, Splunk SPL, Elastic KQL, alert triage, Wireshark, Burp Suite, MobSF, Sysmon

**Engineering:** Python, FastAPI, C++, TypeScript, Next.js, React, Supabase, Docker, Linux, Git

---

## Contact

[LinkedIn](https://www.linkedin.com/in/hemant-kaushal) · [Email](mailto:hemuh877@gmail.com)
