# Application Security Write-Ups

This repository contains curated security analyses developed in controlled,
authorized lab environments.

The focus is on understanding *why* vulnerabilities occur by analyzing language
internals, framework behavior, and protocol design — not on payload memorization
or competition ranking.

## Topics Covered (Representative Analyses)
- Server-Side Template Injection (Python / Flask)
- Insecure Authentication & Plaintext Credential Transmission
- Unsafe File Handling and Execution Contexts
- Trust Boundary and Input Validation Failures

## Methodology
Each write-up follows a consistent analytical structure:
1. Vulnerability identification
2. Root cause analysis
3. Exploitation reasoning
4. Security impact
5. Defensive lessons

## Repository Structure
- `ssti/` — template injection and language introspection flaws
- `auth/` — authentication and credential handling failures
- `file-upload/` — unsafe file handling leading to RCE

## Disclaimer
All material was developed in controlled, authorized environments for
educational purposes only.
