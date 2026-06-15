# <p align="center"><img src="https://raw.githubusercontent.com/aniyomiorg/aniyomi/master/assets/logo.png" alt="Aniyomi Logo" width="80" height="80" /><br>SalmanBappi's Aniyomi Extensions</p>

<p align="center">
  <a href="https://github.com/salmanbappi/sb-extensions-source">
    <img src="https://img.shields.io/github/directory-file-count/salmanbappi/sb-extensions-source/src/all?label=Total%20Extensions&style=for-the-badge&color=7c3aed&logo=github" alt="Total Extensions" />
  </a>
  <a href="https://github.com/salmanbappi/extensions-repo">
    <img src="https://img.shields.io/badge/dynamic/json?query=count&label=Views&color=7c3aed&style=for-the-badge&url=https%3A%2F%2Fapi.counterapi.dev%2Fv1%2Fsalmanbappi%2Fextensions-repo%2Fup" alt="Repository Views" />
  </a>
  <a href="https://discord.gg/fmEaAQDa3z">
    <img src="https://img.shields.io/badge/Discord-Join%20Server-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" />
  </a>
  <a href="https://github.com/salmanbappi/extensions-repo/actions/workflows/update.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/salmanbappi/extensions-repo/update.yml?branch=main&label=Build%20Status&style=for-the-badge&logo=github-actions" alt="Build Status" />
  </a>
</p>

<p align="center">
  A premium, fully-automated extension repository for <strong>Aniyomi</strong> and <strong>Anikku</strong>.<br>
  Providing high-speed access to BDIX-based streaming services, local FTP servers, sports streams, and educational content.
</p>

---

## 📲 Setup Guide

Adding this repository to your app is quick and easy. Follow these simple steps:

```mermaid
graph TD
    A[Open Aniyomi / Anikku] --> B[Go to Settings > Browse]
    B --> C[Select Extension Repositories]
    C --> D[Tap Add and enter Repository URL]
    D --> E[Install extensions from the Anime tab!]
    style A fill:#7c3aed,stroke:#2563eb,stroke-width:2px,color:#fff
    style E fill:#10b981,stroke:#059669,stroke-width:2px,color:#fff
```

1. Open **Aniyomi** or **Anikku** on your device.
2. Go to **Settings** ➔ **Browse** ➔ **Extension repositories**.
3. Tap **Add** and paste the following repository index URL:
   ```text
   https://raw.githubusercontent.com/salmanbappi/extensions-repo/main/index.min.json
   ```
4. Navigate back to the **Extensions** tab under the **Anime** category to view and install all available extensions.

---

## 💬 Community & Support

Have questions, suggestions, or need help setting up? Join the community on Discord to get real-time updates and support:

<p align="center">
  <a href="https://discord.gg/fmEaAQDa3z">
    <img src="https://invidget.glitch.me/fmEaAQDa3z" alt="Discord Server Invite" />
  </a>
</p>

<p align="center">
  👉 <strong><a href="https://discord.gg/fmEaAQDa3z">Join the Discord Server</a></strong> 👈
</p>

---

## 🛠️ Repository Specifications

| Specification | Value / Details |
| :--- | :--- |
| **Source Monorepo** | [salmanbappi/sb-extensions-source](https://github.com/salmanbappi/sb-extensions-source) |
| **Repository Index** | [salmanbappi/extensions-repo](https://github.com/salmanbappi/extensions-repo) |
| **Automation** | Rebuilt instantly via **GitHub Actions** workflows |
| **Signing Key Fingerprint** | `c7ebe223044970f2f9738f600dc25c180d3ed03994e088aaf5709338c57b93af` |

### 🔒 Security & Signing
All extensions provided by this repository are built, packaged, and signed securely. Verify the fingerprint of any installed package against the official signature fingerprint listed above to guarantee the authenticity and integrity of your downloads.

---

## ⚙️ Maintenance & Updates
This repository is automatically updated whenever new extension versions are compiled in the source monorepo. The CI/CD pipelines automate the APK extraction, package name mapping, SHA-256 calculation, and repository metadata regeneration to ensure you always receive the latest releases.