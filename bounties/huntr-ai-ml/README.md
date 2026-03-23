# huntr.com AI/ML Bug Bounties

## Overview

huntr (huntr.com) is a dedicated bug bounty platform focused exclusively on **AI/ML and open-source software** vulnerabilities. The platform connects security researchers with maintainers of popular AI/ML frameworks, libraries, and tools to identify and fix security issues before they can be exploited.

- **Platform:** huntr.com
- **Focus:** AI/ML frameworks, open-source ML libraries, LLM applications
- **Website:** [https://huntr.com](https://huntr.com)

## Payout Structure

| Severity | Payout Range |
|----------|-------------|
| Critical | $3,000 - $10,000+ |
| High | $1,000 - $3,000 |
| Medium | $250 - $1,000 |
| Low | $50 - $250 |

Payouts vary by project and impact. High-profile AI/ML frameworks typically offer higher bounties.

## Scope

### In-Scope Targets

- **ML Frameworks:** PyTorch, TensorFlow, scikit-learn, Hugging Face libraries
- **LLM Tools:** LangChain, LlamaIndex, vector databases, inference servers
- **ML Operations:** MLflow, Kubeflow, Weights & Biases integrations
- **AI Infrastructure:** Model serving platforms, training pipelines
- **Open-Source AI Projects:** Various community-maintained AI/ML tools

### Vulnerability Types of Interest

- Remote Code Execution (RCE) via model deserialization
- Prompt injection in LLM applications
- Server-Side Request Forgery (SSRF) in ML pipelines
- Path traversal in model loading/saving
- Arbitrary file read/write through ML operations
- Dependency confusion in ML package ecosystems

### Out of Scope

- Denial of Service without security impact
- Issues in deprecated or unmaintained projects
- Theoretical vulnerabilities without practical exploitation
- Social engineering attacks

## How to Get Started

1. Visit [https://huntr.com](https://huntr.com)
2. Create an account and complete your profile
3. Browse available AI/ML bounty programs
4. Review the specific scope for each project
5. Submit vulnerabilities through the huntr dashboard
6. Work with maintainers on fixes and earn bounties

## What To Look For

- **Model deserialization RCE:** Pickle, SavedModel, ONNX loading vulnerabilities
- **Prompt injection:** Bypassing safety filters in LLM applications
- **Supply chain attacks:** Malicious model files, compromised packages
- **SSRF in ML pipelines:** Accessing internal services via training data URLs
- **Path traversal:** Reading/writing arbitrary files through model paths
- **Authentication bypasses:** In ML serving APIs and dashboards
- **Data poisoning vectors:** Manipulating training data through input channels
- **Notebook execution:** RCE via Jupyter notebook or similar environments

## Rules & Requirements

- **KYC:** Basic identity verification for payouts
- **Proof of Concept:** Required - must demonstrate exploitability
- **Responsible Disclosure:** Coordinated disclosure with maintainers
- **Fix Collaboration:** Researchers are encouraged to submit PRs alongside reports
- **Duplicate Policy:** First valid report wins
- **Report Quality:** Clear reproduction steps, impact assessment, and suggested fix

## Resources

- **huntr Platform:** [https://huntr.com](https://huntr.com)
- **huntr Blog:** [https://huntr.com/blog](https://huntr.com/blog)
- **Disclosed Vulnerabilities:** Browse past findings on the platform
- **AI/ML Security Research:** OWASP ML Top 10, ATLAS MITRE framework

## Tips

- AI/ML deserialization bugs (pickle, torch.load) are extremely common and often critical
- LLM applications using LangChain/LlamaIndex are a growing attack surface
- Focus on model loading paths - many frameworks trust model files implicitly
- Check for SSRF in any feature that fetches remote resources (datasets, models)
- Jupyter notebook servers and ML dashboards often have weak authentication
- Vector databases and RAG systems introduce new injection vectors
- The AI/ML security space is still maturing - novel vulnerability classes are being discovered regularly

## Status: ACTIVE - Checked March 22, 2026
