# Security Incident Severity

**Severity** is a crucial concept in handling of security incidents. It is both a concept that is classified into levels, and according to the context.

## Severity Levels

| Severity | Definition | Asset Loss | Data Loss | Data Leak | User Impact | Examples |
| --- | --- | --- | --- | --- | --- | --- |
| High | (i) Loss of assets, (ii) leak/loss of critical data or (iii) systemic adverse impact to end users | Yes--any amount | Critical or protected | Critical | Systemic | (1) system outage by DDoS; (2) hacked crypto assets or keys; (3) loss of business-critical data; (4) loss of context data, leading to outage | 
| Medium | (i) Leak/loss of protected data, or (ii) partial adverse impact to end users | No | Protected | Protected | Partial | (1) Attack renders features(s) unavailable; (2) leakage of data protected for compliance | 
| Low | (i) Leak/loss of non-public data, but not protected, or (ii) some system interruption requiring sysadmin intervention, with little-to-no end-user impact | No | No | Unclassified | No | (1) System intrusion (without critical or protected data leakage); (2) attack destablilizes infrastructure (without significant end user impact) | 
| Informational | Leak of system specification information, without impact to end users | No | No | Unclassified | No | (1) leak of OS or hardware specifications from APIs | 

## Context-Dependent Severity Types

| Type | Definition | Context |
| --- | --- | --- |
| Actual severity (or Impact) | The degree of severity that the incident actually caused | This type of severity can be assessed in post-mortem |
| Potential severity (or Risk) | The the highest degree severity possible from a security incident or vulnerability | This type of severity needs to be continuously assessed as new information comes during a security incident |

