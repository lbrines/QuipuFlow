# QuipuFlow

**Configure once. Publish everywhere.**
An OSS experiment to automate your documentation from the repository to multiple platforms (Confluence, Notion, SharePoint).

---

## 🚩 The Problem

We know technical documentation is often a headache:

* ❌ Breaks developer workflow.
* ❌ Quickly becomes outdated.
* ❌ Locked into platforms that create vendor dependency.

---

## ✅ The QuipuFlow Proposal

We are exploring a solution where the **repository is the single source of truth**.
Each code change synchronizes documentation across your chosen destinations.

```mermaid
flowchart LR
    A[Git Repository] --> B[CI/CD Pipeline]
    B --> C[Conversion]
    C --> D[Confluence]
    C --> E[Notion]
    C --> F[SharePoint]
```

This is still under construction 🚧, but we want to validate if it solves a real problem for developers and enterprises.

---

## 🛠 Quick Example (prototype)

```yaml
# docs_publish.yml
docs:
  source: /docs
  targets:
    - confluence
    - notion
  formats:
    - markdown
    - html
publish: true
```

The idea is simple: **a single YAML file** keeps your documentation synchronized.

---

## 🎯 Why it might matter

### For developers

* 🔄 Document without leaving the repository.
* 🚀 Keep documentation always updated with every PR.

### For enterprises

* 📦 Avoid lock-in with a single provider.
* 💸 Reduce costs of documentation migration.
* 🔐 Greater control and compliance by centralizing information.

👉 We want to validate if these benefits are relevant for your team.

---

## 🌍 Open Source Philosophy

QuipuFlow is OSS under **Apache 2.0**.
Our intention is to build this project **with the community from day one**.

* The core will always be free.
* We are exploring an open-core model with premium connectors.

👉 See the [LICENSE](./LICENSE) file for more details.

---

## 🚀 How you can help now

1. Join the [waitlist](https://quipuflow.com) for early access.
2. Open an [issue](./issues) with your feedback or use case (even short notes are valuable).
3. Share the project if you think your team would benefit.

---

## 📜 License

This project is distributed under the **Apache 2.0** license.
See the [LICENSE](./LICENSE) file for more information.

---
