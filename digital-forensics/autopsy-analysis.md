
# Insider Threat Investigation

`DFIR` · `ARTIFACT ANALYSIS` · `INSIDER THREAT`

## 01 // Overview

A simulated digital forensic investigation examining a workstation disk image for potential unauthorized access to proprietary information and organizational policy violations.

## 02 // Technical Environment

| Component | Specification |
| :--- | :--- |
| Forensic Platform | Autopsy 4.19.1 |
| Environment | Windows |
| Evidence Source | Workstation disk image |
| Assessment Type | Digital artifact analysis |

## 03 // Methodology

- Disk image ingestion and processing.
- Deleted file identification and extraction.
- File metadata and timestamp analysis.
- Targeted keyword searches.
- Document and web-related artifact examination.

Ingest modules included Recent Activity, Hash Lookup, File Type Identification, Encryption Detection, Picture Analyzer, and Email Parser.

## 04 // Findings

### Deleted File Analysis

Identified and exported 12 deleted files for further forensic examination, including documents containing potentially sensitive business information.

![Deleted File Analysis](./images/deleted-files.png)

### Metadata Analysis

Examined document metadata, including ownership attributes and timestamps, to support investigative correlation.

![Metadata Analysis](./images/metadata-analysis.png)

### Keyword Analysis

Targeted keyword searches identified documents containing potentially confidential and proprietary information.

![Keyword Analysis](./images/keyword-analysis.png)

### Additional Artifacts

Identified documents containing sensitive business strategies, technical diagrams, and material discussing cryptocurrency anonymity.

These artifacts warrant further investigation but do not independently establish malicious intent or unauthorized data transfers.


## 05 // Assessment

The identified artifacts present indicators consistent with potential insider threat activity and suspected trade secret misappropriation.

The presence of potentially proprietary business documents, technical methodologies, and confidential diagrams raises concerns regarding compliance with the organization's Non-Disclosure Agreement (NDA). Cryptocurrency anonymity-related artifacts also warrant further examination for potential Acceptable Use Policy (AUP) violations.

Additional evidence is required to establish attribution, authorization status, malicious intent, and whether sensitive information was transferred externally.

## 06 // Recommendations

- Preserve identified evidence and associated metadata.
- Correlate findings with access and network activity logs.
- Review applicable information handling policies.
- Escalate findings to security and legal stakeholders.

## Appendix A // Supporting Evidence

[Supplemental Forensic Evidence](./appendix/supporting-evidence/)

---

Conducted independently within a simulated academic environment.
Published evidence has been selectively redacted to limit disclosure.

