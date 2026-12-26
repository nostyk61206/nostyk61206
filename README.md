### Hi, I'm HUADUYHUNG

Aspiring **System Administrator** and **SOC Analyst (Blue Team)** currently seeking an **Intern / Fresher** opportunity. I build and validate hands-on defensive labs covering Linux & containerized infrastructure, Web/API application firewalls, centralized log monitoring, and network packet forensics.

*Định hướng System Administration & SOC / Blue Team — đang tìm kiếm cơ hội thực tập / fresher trong mảng vận hành hệ thống Linux, giám sát SIEM, WAF và phân tích lưu lượng mạng.*

---

### Focus Areas

- **Linux & Container Operations:** Linux administration, Docker / Docker Compose networking, reverse proxy & TLS configuration
- **SIEM & Log Monitoring:** Structured JSON log pipelines (`Promtail` → `Grafana Loki` → `Grafana` SOC dashboards)
- **Web & API Protection (WAAP):** `OWASP Coraza WAF` + `OWASP CRS v4`, anomaly scoring, false-positive rule tuning, JWT / OpenAPI schema & rate-limit enforcement
- **Network Traffic Forensics:** `.pcap` / `.pcapng` packet parsing, TCP stream reassembly, and multi-vector anomaly triage
- **Incident Triage & Response:** Evidence-driven log investigation, threat profiling, and automated incident reporting

---

### Skills & Tools

**Systems & Infrastructure**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![WSL2](https://img.shields.io/badge/WSL2-0078D6?style=flat-square&logo=windows&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker%20Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=flat-square&logo=caddy&logoColor=white)

**WAF, SIEM & Network Forensics**

![OWASP Coraza](https://img.shields.io/badge/OWASP%20Coraza-0F766E?style=flat-square)
![OWASP CRS](https://img.shields.io/badge/OWASP%20CRS%20v4-0F766E?style=flat-square)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Loki](https://img.shields.io/badge/Grafana%20Loki-F46800?style=flat-square&logo=grafana&logoColor=white)
![Promtail](https://img.shields.io/badge/Promtail-4B5563?style=flat-square)
![PCAP Forensics](https://img.shields.io/badge/PCAP%20Analysis-dpkt%20%7C%20GeoIP2-10B981?style=flat-square)

**Languages & Frameworks**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

### Featured Projects

- **[PCAP Network Forensics](https://github.com/nostyk61206/pcap-network-forensics)** — SOC triage and network forensics tool (`Python`, `dpkt`, `Pandas`, `Streamlit`, `Plotly`, `GeoIP2`) that parses `.pcap`/`.pcapng` files, performs TCP stream reassembly, detects port scans, floods, web anomalies, DNS tunneling, and suspicious TLS SNI, and exports standalone PDF/HTML reports (processing 400,000+ packets in under 15 seconds).
- **Enterprise WAF / WAAP with OWASP Coraza** — *Private — source available on request (thesis project)*
  - Multi-container defensive gateway built with `Caddy v2`, `OWASP Coraza v3`, `OWASP CRS v4`, a custom Go middleware (`waap_guard` for JWT HS256 verification, token-bucket rate limiting, and outbound PII masking), and `Grafana + Loki + Promtail` SOC monitoring.
  - Verified on an automated benchmark suite (small, self-written): **24/24** attack cases protected (Web **12/12**, API **12/12**), false positives **0/6** on the tuning set, **1/6** on a separate hold-out set and **1/300** on everyday Vietnamese texts, and **+4.62 ms** mean latency overhead at **690.6 RPS** over HTTP.

---

### Contact

- Email: [hungfa2006@gmail.com](mailto:hungfa2006@gmail.com)
