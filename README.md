Flowchart 1
Threat Hunting & Intelligence Generation
Malware sample → static/dynamic/RE analysis → IOC extraction → threat hunting across enterprise → enrichment (MITRE ATT&CK, actor profiling) → STIX object generation → publish via TAXII

Flowchart 2
Detection & Alerting
TAXII ingestion → Python script polls STIX bundles → categorise IOCs (IP / domain / hash) → load into Wazuh CDB lists → auto-generate detection rules → continuous monitoring → SOC alert on match
