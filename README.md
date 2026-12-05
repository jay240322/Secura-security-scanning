<div align="center">
  <a href="https://secura.ink">
    <img alt="secura-icon" src="https://github.com/user-attachments/assets/c2217a84-f855-44f9-89e9-5bcb71b76727" width="150" height="150"/>
  </a>

  # Secura — Autonomous PR Code Intelligence & Code Security 

  **Cut Code Review Time. Stop Secret Leaks Before Merge.**

  **[🌐 Website: secura.ink](https://secura.ink)** &nbsp;•&nbsp; **[⚡ GitHub App: secura-security-scanner](https://github.com/apps/secura-security-scanner)**

  <br />

  [![Install GitHub App](https://img.shields.io/badge/Install_GitHub_App-secura--security--scanner-0F172A?style=for-the-badge&logo=github&logoColor=38BDF8&labelColor=0F172A&color=1E293B)](https://github.com/apps/secura-security-scanner)
  [![Website](https://img.shields.io/badge/Website-secura.ink-0F172A?style=for-the-badge&logo=googlechrome&logoColor=38BDF8&labelColor=0F172A&color=1E293B)](https://secura.ink)
  [![Zero Retention](https://img.shields.io/badge/Zero_Retention-0%25_Code_Stored-0F172A?style=for-the-badge&logo=shield&logoColor=10B981&labelColor=0F172A&color=064E3B)](#zero-code-retention)
</div>

---

## Overview

**Secura** is an autonomous security co-pilot and pre-merge GitHub App that inspects pull request diffs in milliseconds for **exposed credentials**, **AST-level SAST vulnerabilities**, and **duplicated business logic**—enforcing automated merge gates with zero false alarms and zero source code retention.

---

## System Architecture
Below is the high-level architecture for **SECURA**, designed to be highly scalable, secure, and asynchronous. 

<img width="1376" height="768" alt="secura_system_design" src="https://github.com/user-attachments/assets/32f4301d-94c1-4406-9509-0485baebe80c" />

---

## Key Capabilities

- **100+ High-Entropy Secret Signatures:** Combines Shannon entropy scoring with provider-specific validation across payment gateways, cloud infrastructure, LLM APIs, databases, VCS tokens, and private cryptographic keys—while ignoring test mocks and documentation placeholders.
- **Deep AST SAST Engine:** Deconstructs code into Abstract Syntax Trees (Tree-Sitter) to detect **SQL Injection, Command Injection, SSRF, Path Traversal, Insecure Deserialization, and XSS sinks**, distinguishing genuine injection vectors from safe parameterized inputs.
- **Token-Based Code Duplication Intelligence:** Uses sliding-window **Rabin-Karp token hashing** to catch duplicated business logic across repository files while stripping boilerplate imports, brackets, and syntax noise.
- **Automated PR Merge Gates:** Integrates natively with the **GitHub Checks API** (`Success`, `Neutral` Advisory, and `Failure` conclusions) to lock the PR merge button when critical secrets or high-confidence vulnerabilities are detected.
- **Clean PR Automation & Redaction:** Posts a single updating summary comment alongside inline diff review annotations (up to 50 per run) with actionable remediation steps. Detected secrets are SHA-256 hashed and visually masked (`sk_live_••••••`) so raw tokens never leak in logs or PR threads.
- **Granular Policy & Confidence Gating:** Configure strict merge blocking on production branches and advisory gating on development branches via `security-policy.yml`, using confidence filters so low-confidence heuristics never stall velocity.

---

## Comprehensive Secret Coverage

| Category | Detected Credentials & Patterns |
| :--- | :--- |
| **Payment Gateways** | Stripe live secrets (`sk_live_*`), Square production tokens (`sq0csp-*`), PayPal credentials, Braintree keys, live billing hooks |
| **Cloud Infrastructure** | AWS Access Key IDs (`AKIA[0-9A-Z]{16}`) & secret keys, GCP Service Account JSONs, Azure connection strings, DigitalOcean PATs (`dop_v1_*`) |
| **Model & LLM Services** | OpenAI project API tokens (`sk-proj-*`), Anthropic Claude keys (`sk-ant-api03-*`), HuggingFace tokens (`hf_*`), Cohere & Replicate API tokens (`r8_*`) |
| **Data Stores & Storage** | PostgreSQL URIs (`postgresql://...`), MongoDB connection strings (`mongodb+srv://...`), Redis auth tokens, MySQL credentials |
| **VCS & Auth Tokens** | GitHub PATs (`ghp_*`, `github_pat_*`), GitHub OAuth secrets, GitLab tokens (`glpat-*`), npm publish tokens (`npm_*`) |
| **Cryptographic Keys** | Private RSA, OpenSSH, PGP, and EC private key blocks, plus committed SSL/TLS certificates |

---

## Secura vs. Legacy Security Scanners

| Feature | Secura | Traditional Scanners |
| :--- | :--- | :--- |
| **Scan Latency** | `< 50ms` In-Memory AST (`< 1.2s` average gate check) | 5 to 12 minutes (heavy CI runner wait) |
| **Code Retention Policy** | **0%** (inspected ephemerally in volatile memory) | Clones full repository to vendor disk |
| **Secret Detection & Redaction** | 100+ provider detectors + SHA-256 / visual masking | Generic regex that leaks tokens in logs |
| **SAST Accuracy** | AST injection checks + safe parameter validation | Noisy regex flagging static queries & mocks |
| **Duplicate-Code Intelligence** | Rabin-Karp token hashing (strips boilerplate) | Blind diff matching or unsupported |
| **Pull Request Integration** | Check Runs + single updating summary + inline reviews | Comment spam on every rescan |
| **Merge Policy Gating** | 3-tier conclusion + confidence filter | Binary pass/fail without confidence weighting |
| **Setup Friction** | 30-second 1-click GitHub App (zero YAML required) | Custom Dockerfiles, CI YAML & secret config |

---

## Zero-Trust Architecture & Compliance

Built to align with **OWASP A02 (Cryptographic Failures)**, **CWE-798 (Hard-coded Secrets)**, **SOC 2**, and **ISO 27001** data masking controls:

- **100% In-Memory Analysis:** Diffs stream ephemerally into volatile memory over **TLS 1.3**, execute in milliseconds, and vanish immediately upon completion. Source code is never written to disk or used to train machine learning models.
- **Least-Privilege GitHub App Scopes:**
  - `Pull requests (Read & Write)` — Publish check runs and inline line-level reviews.
  - `Contents (Read)` — Inspect modified diff lines in open PRs.
  - `Metadata (Read)` — Resolve repository names and commit SHAs.
- **Strictly Excluded Permissions:** No write access to source code or branches, no access to commit history beyond PR diffs, no organization/user admin access, and no access to repository secrets or deployment environments.
- **1-Click Control:** Enable per-repository or account-wide and uninstall anytime via GitHub Settings with zero orphaned tokens.

---

## Security, Privacy & Compliance

Secura is built from the ground up to satisfy strict DevSecOps and enterprise compliance standards:

- **Zero Code Retention Policy:** Your source code is never written to disk, logged, indexed, or used to train machine learning models.
- **OWASP A02 (Cryptographic Failures):** Prevents accidental exposure of sensitive keys, tokens, and certificates in version control.
- **CWE-798 (Use of Hard-coded Credentials):** Blocks hard-coded secrets at the pull request boundary before commit history is polluted.
- **SOC 2 Ready & TLS 1.3:** Ephemeral memory processing paired with end-to-end TLS 1.3 encryption in transit.

---

## Frequently Asked Questions

- **Does Secura store or retain our source code?**
  No. Pull request diffs are streamed into memory, scanned in milliseconds, and immediately purged. Zero source code is ever saved to persistent storage.
- **How long does setup take?**
  Roughly 30 seconds. There are no `.yml` workflow files to configure, no CLI binaries to maintain, and no CI runner minutes consumed.
- **Is Secura free for individual developers and open-source?**
  Yes—Secura offers free protection for both public and private repositories so individual developers and teams can start securing PRs immediately.

---

## Getting Started

1. Visit the official **[Secura Security Scanner GitHub App](https://github.com/apps/secura-security-scanner)** page (or sign in via **[secura.ink](https://secura.ink)**).
2. Click **Install** and grant access to **All repositories** or **Only select repositories** (supports both public and private repos).
3. Open or update any pull request—Secura will immediately begin protecting your codebase with automated pre-merge security gates.

---

## Links & Resources

- **Platform & Live Demo:** [secura.ink](https://secura.ink)
- **GitHub App Installation:** [github.com/apps/secura-security-scanner](https://github.com/apps/secura-security-scanner)
- **Author:** [Jay Patel](https://jaypatel.online) ([@jay240322](https://github.com/jay240322))
