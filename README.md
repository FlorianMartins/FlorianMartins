### Hi, I'm Florian Martins — AI Security & LLMOps Engineer

Based in Switzerland 🇨🇭 · Building **auditable, privacy-first AI systems**, **governed autonomous agents**, and **hardened local LLM infrastructure**.

> *My core focus: making AI systems safe enough for regulated environments (banking, healthcare, defense and personal use) where data cannot leak, agent actions must be bounded by code rather than prompts, and every model artifact must be verifiable.*

---

### 🛡️ Flagship Open-Source Projects

#### 1. AI Governance, Supply Chain & Guardrails
* **[Regent](https://github.com/FlorianMartins/regent)** - Governed AI agents for DevOps automation. Every action runs under an explicit YAML mandate (`L0`–`L3`), enforced by a phase gate, an independent critic, untrusted-data fencing (OWASP LLM01), and a hash-chained audit ledger. *(Python, OPA/Rego, Sigstore, SLSA L2)*
* **[Lineage MLOps](https://github.com/FlorianMartins/lineage-mlops)** - End-to-end secured MLOps lifecycle for small language models: dataset poisoning & PII checks, pinned safetensors, canary privacy/safety gates, cosign release signatures, drift monitoring, and compliance mapping (EU AI Act, NIST AI RMF, OWASP LLM Top 10).
* **[CloudGuard-IaC](https://github.com/FlorianMartins/cloudguard-iac)** - Shift-left static security scanner for Terraform (custom HCL2 parser) and Dockerfiles with 31 detection rules and SARIF 2.1.0 integration.
* **[LLM Guardrail Proxy](https://github.com/FlorianMartins/llm-guardrail-proxy)** & **[LLM Security Lab](https://github.com/FlorianMartins/LLM-security-lab)** - Runtime filtering, prompt-injection defense, and OWASP LLM Top 10 red-teaming benchmarks.

#### 2. Sovereign & Privacy-First AI Tooling (The *Hivey* Ecosystem)
* **[Hivey-VScode](https://github.com/FlorianMartins/hivey-vscode)** - Sovereign coding assistant for VS Code with zero runtime dependencies and zero telemetry. Local-first routing (Ollama/llama.cpp), reversible client-side PII/secret pseudonymization before any cloud escalation, and hash-chained egress logs. *(TypeScript)*
* **[Hivey Browser](https://github.com/FlorianMartins/hivey-browser)** & **[Hivey AI Sidebar](https://github.com/FlorianMartins/HiveyAI-Sidebar)** - Custom privacy-hardened Chromium build (cross-compiled for Windows/Linux) paired with an in-browser local RAG (`transformers.js` + WASM) and sandboxed browser agent.
* **[HiveyCode Studio](https://github.com/FlorianMartins/HiveyCode)** - Agentic web coding studio running code generation and verification inside ephemeral, network-isolated Docker containers (`--network none`, `--read-only`, `--cap-drop ALL`).

#### 3. Local Inference & Deterministic Evaluation
* **[Qwen Self-Hosted Serving](https://github.com/FlorianMartins/qwen-selfhosted-serving)** - Production serving of `Qwen3.8-27B` on a single RTX 3090: lossless MTP speculative decoding (~2× throughput), KLD-validated quantization, per-user key gateway, and hardened systemd/Caddy deployment.
* **[Hivey Fine-Tune](https://github.com/FlorianMartins/hivey-finetune)** - LoRA fine-tuning & MoE pruning pipeline for local browser agents evaluated against deterministic, real-world task checks rather than LLM-as-a-judge.
* **[Shared Workflows](https://github.com/FlorianMartins/shared-workflows)** - Reusable GitHub Actions security baseline (SHA-pinned actions, `gitleaks`, `actionlint`, `zizmor`, Trivy, SBOM generation).

---

### 🔧 Core Stack & Security Practices
* **AI & LLMOps:** `llama.cpp`, `vLLM`, `Ollama`, LoRA fine-tuning, Speculative Decoding (MTP), RAG (`ONNX/WASM`), deterministic eval harnesses.
* **AI & Cloud Security:** OWASP LLM Top 10, prompt-injection isolation, reversible PII redaction, `OPA / Rego`, `Sigstore / cosign`, `SLSA`, SBOM / ML-BOM, `Trivy`, `gitleaks`, `CodeQL`.
* **Languages & Infra:** `Python` (`mypy --strict`, `ruff`), `TypeScript`, `Bash`, `Docker` (rootless/hardened), `Terraform`, `GitHub Actions`.

---

### 📫 Get in Touch
* **Looking for:** `AI Security Engineer` · `AI / LLMOps Engineer` · `DevSecOps (AI)` roles (Switzerland/Europe - Hybrid / Remote)
* **LinkedIn:** [florian-martins-eu](https://www.linkedin.com/in/florian-martins-eu/)
* **Email:** florian.martins@gmail.com
