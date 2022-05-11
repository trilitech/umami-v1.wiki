# Security Incident Severity

**Severity** is a crucial concept in handling of security incidents. It is both a concept that is classified into levels, and according to the context.

## Data Classification

The definition of severity below refers to data classifications, as follows:

| Classification | Definition | Implication | Examples |
| --- | --- | --- | --- |
| Critical | Data that must be guarded (i) for business reasons, or (ii) that leaves assets at risk | Leak or loss of critical data may mean having to shut down | (1) Cryptographic private keys or (2) proprietary source code |
| Protected | Data that must be guarded (i) for compliance/regulatory reasons | Leak or loss may imply having to disclose the event | (1) Loss or leak of personal data as per GDPR |
| Sensitive | Data that should be guarded as it may be used in an adverse manner | Case-by-case | (1) Leak of server logs |
| Unclassified | Data that does not meet criteria of above classifications | None | (1) Leak of OS or server specifications or (2) otherwise publicly available information |

## Severity Levels

| Severity | Definition | Asset Loss | Data Loss | Data Leak | User Impact | Examples |
| --- | --- | --- | --- | --- | --- | --- |
| High | (i) Loss of assets, (ii) leak/loss of critical data or (iii) systemic adverse impact to end users | Yes--any amount | Critical or protected | Critical | Systemic | (1) system outage by DDoS; (2) hacked crypto assets or keys; (3) loss of business-critical data; (4) loss of context data, leading to outage; (5) attack acts on behalf of user; | 
| Medium | (i) Leak/loss of protected data, or (ii) partial adverse impact to end users | No | Protected | Protected | Partial | (1) Attack renders features(s) unavailable; (2) leakage of data protected for compliance | 
| Low | (i) Leak/loss of non-public data, but not protected, or (ii) some system interruption requiring sysadmin intervention, with little-to-no end-user impact | No | No | Sensitive | No | (1) System intrusion (without critical or protected data leakage); (2) attack destablilizes infrastructure (without significant end user impact) | 
| Informational | Leak of system specification information, without impact to end users | No | No | Unclassified | No | (1) leak of OS or hardware specifications from APIs | 

## Context-Dependent Severity Types

| Type | Definition | Context |
| --- | --- | --- |
| Actual severity (or Impact) | The degree of severity that the incident actually caused | This type of severity can be assessed in post-mortem |
| Potential severity (or Risk) | The the highest degree severity possible from a security incident or vulnerability | This type of severity needs to be continuously assessed as new information comes during a security incident |

