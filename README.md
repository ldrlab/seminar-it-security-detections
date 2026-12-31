# seminar-it-security-detections

Detection rules and log analysis for common authentication attacks.

## Overview

This repository contains practical detection content for two authentication
attacks: **password spraying** and **credential stuffing**.

- Sigma rules for detecting both attacks in authentication logs
- A Python script that analyzes logs for these attack patterns
- Documentation of each attack and its MITRE ATT&CK mapping

## Attacks covered

| Attack | MITRE ATT&CK | Short description |
|--------|--------------|-------------------|
| Password Spraying | T1110.003 | Commonly used passwords tried against many accounts |
| Credential Stuffing | T1110.004 | Leaked credential pairs tried against a service |

## Repository structure

```
sigma/       Sigma detection rules (.yml)
analysis/    Python log analysis script and sample logs
```

## Sigma rules

*Work in progress.*

## Log analysis script

*Work in progress.*

## Disclaimer

All logs in this repository are synthetic. This project is for
educational and defensive purposes only.
