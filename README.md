# AI Security Labs

Hands-on AI security investigations and defensive engineering exercises covering LLM applications, RAG systems, AI agents, and AI supply-chain security.

> **Portfolio status:** Exercises are marked complete only after practical testing, evidence review, and documentation.

## Project structure

```text

AI-Security-Labs/
├── Challenges/
│   ├── 01-Prompt-Injection/
│   ├── 02-LLM-Application-Security/
│   ├── 03-RAG-Security/
│   ├── 04-AI-Agent-Security/
│   ├── 05-AI-Data-Leakage/
│   └── 06-AI-Supply-Chain/
├── Evidence/
├── Reports/
├── Playbooks/
├── Resources/
└── README.md
```

## Documentation standard

Each challenge will include, where applicable:
- Scenario, objective, scope, and lab environment
- Investigation methodology and reproducible test steps
- Evidence, observations, and technical analysis
- Relevant OWASP guidance and MITRE ATLAS techniques
- Impact, limitations, and root-cause analysis
- Mitigations and validation / retest results
- A final investigation report and operational playbook

## Playbooks

Playbooks translate findings into repeatable defensive procedures. They may include:
- Detection and alert triage
- Investigation steps and evidence collection
- Containment and recovery considerations
- Escalation criteria and decision points
- Mitigation, validation, and lessons learned

Playbooks are defensive guidance for authorized environments. They do not replace application-specific incident response procedures.

## Frameworks and references

- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [OWASP GenAI Security Project](https://genai.owasp.org/)
- [MITRE ATLAS](https://atlas.mitre.org/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [OWASP CycloneDX](https://cyclonedx.org/)

## Safety

All testing is restricted to deliberately vulnerable training labs, systems I own, or environments for which I have explicit authorization. Use synthetic data and dummy secrets. Never test against production systems or access real users' data without authorization.
# AI Security Labs

Hands-on learning and practical security research focused on securing Generative AI applications, Large Language Models (LLMs), AI agents, and AI supply chains.

## Learning Areas

- Prompt Injection and Jailbreaks
- LLM Application Security
- Retrieval-Augmented Generation (RAG) Security
- AI Agent Security
- Sensitive Information Disclosure
- AI Model and Data Security
- AI Supply Chain Security
- Software and AI Bill of Materials (SBOM / CycloneDX)

## Lab Documentation

Each investigation aims to document:

1. Objective
2. Lab environment
3. Vulnerability or attack scenario
4. Testing methodology
5. Evidence and observations
6. Security impact
7. Mitigation
8. Retesting and lessons learned

## Frameworks and Resources

- OWASP Top 10 for LLM Applications
- OWASP AI Security resources
- MITRE ATLAS
- NIST AI Risk Management Framework
- OWASP CycloneDX

## Disclaimer

All exercises are conducted in authorised labs, controlled environments, or deliberately vulnerable applications for educational purposes.

This repository represents hands-on learning and independent research, not professional penetration-testing engagements.
