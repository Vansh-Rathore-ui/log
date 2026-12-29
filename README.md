# LogIQ 🛡️

<div align="center">

![LogIQ](https://img.shields.io/badge/LogIQ-v1.0.0-00ff96?style=for-the-badge&logo=security&logoColor=white)

**Advanced AI-Powered Cybersecurity Platform for Threat Detection & Analysis**

[![MIT License](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.7+-blue.svg?style=flat-square&logo=python)](https://python.org)
[![Next.js](https://img.shields.io/badge/Next.js-15-black.svg?style=flat-square&logo=next.js)](https://nextjs.org)
[![MITRE ATT&CK](https://img.shields.io/badge/MITRE-ATT%26CK-red.svg?style=flat-square)](https://attack.mitre.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-Latest-009688.svg?style=flat-square&logo=fastapi)](https://fastapi.tiangolo.com)

[🚀 Quick Start](#-quick-start) • [📖 Documentation](#-documentation) • [🛠️ Features](#-features) • [🤝 Contributing](#-contributing)

</div>

---

## 🎯 Overview

LogIQ is an AI-enhanced cybersecurity platform that combines **security log analysis**, **MITRE ATT&CK framework integration**, and **intelligent threat detection** into a unified solution.

It is designed to simplify security monitoring and investigation by transforming raw system logs into meaningful security insights.

LogIQ brings together automated log collection, AI-powered analysis, semantic search, and an interactive dashboard to help users identify suspicious activities and understand potential threats.

### 🌟 Why LogIQ?

- 🧠 **AI-Powered Analysis:** Uses Google Gemini and AWS Bedrock Titan embeddings for intelligent threat analysis.
- 🎯 **MITRE ATT&CK Integration:** Connects security events with relevant MITRE ATT&CK tactics and techniques.
- ⚡ **Automated Monitoring:** Collects and processes Windows Event Logs.
- 🖥️ **Modern Dashboard:** Provides an interactive Next.js interface for security monitoring.
- 🔧 **CLI Automation:** Offers command-line tools for managing monitoring and analysis workflows.
- 📊 **Semantic Search:** Uses ChromaDB for vector-based similarity search and contextual retrieval.

## 🏗️ Architecture

LogIQ consists of three primary components:

```text
┌────────────────────┐
│   🖥️ Client        │
│   Next.js          │
│                    │
│  • Dashboard       │
│  • Threat Analytics│
│  • MITRE Search    │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│   🚀 Server        │
│   FastAPI          │
│                    │
│  • REST API        │
│  • Threat Analysis │
│  • RAG Integration │
│  • Database Access │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│   🤖 AI Agent      │
│   Python CLI       │
│                    │
│  • Log Collection  │
│  • AI Analysis     │
│  • MongoDB Sync    │
│  • Automation      │
└────────────────────┘
```

### Technology Stack

| Component | Technology |
|---|---|
| Frontend | Next.js 15, React |
| Backend | Python, FastAPI |
| AI Analysis | Google Gemini |
| Embeddings | AWS Bedrock Titan |
| Vector Database | ChromaDB |
| Database | MongoDB |
| Threat Intelligence | MITRE ATT&CK |
| Encryption | PBKDF2, Fernet |

## ✨ Features

### 🔍 Threat Detection & Analysis

- **Security Log Monitoring:** Collects Windows Security and System Event Logs.
- **AI-Powered Classification:** Analyzes suspicious activities and assesses threat severity.
- **MITRE ATT&CK Mapping:** Helps associate security events with relevant attack techniques.
- **Vector Similarity Search:** Uses ChromaDB for contextual retrieval and pattern matching.

### 📊 Interactive Dashboard

- **Executive Summary:** Overview of security events and threat activity.
- **Timeline Visualization:** Chronological tracking of security incidents.
- **MITRE Framework Search:** Explore tactics and techniques.
- **Security Monitoring:** Centralized visibility into collected events.

### 🛠️ CLI & Automation

- **Authentication:** Credential management with encryption.
- **Monitoring Profiles:** Configurable log source settings.
- **Scheduled Analysis:** Supports automated monitoring workflows.
- **Export Capabilities:** JSON and CSV report generation.

### 🔐 Security & Integration

- **Encrypted Storage:** PBKDF2-based key derivation and Fernet encryption.
- **MongoDB Integration:** Persistent storage and retrieval of security events.
- **AWS Bedrock:** Embedding generation.
- **REST API:** Backend integration through FastAPI.

## 🚀 Quick Start

### Prerequisites

- Python 3.7+
- Node.js 18+
- MongoDB (local or cloud)
- AWS account with Bedrock access
- Google Gemini API key

### 1. Clone the Repository

```bash
git clone https://github.com/Vansh-Rathore-ui/log.git
cd log
```

### 2. Configure the Backend

```bash
cd server

python -m venv venv
```

Activate the virtual environment.

**Windows:**

```powershell
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the required environment variables and credentials.

If an `.env.example` file exists:

```bash
cp .env.example .env
```

Update `.env` with your configuration.

### 3. Start the Backend

```bash
python main.py
```

### 4. Configure the Frontend

Open another terminal:

```bash
cd client
npm install
npm run dev
```

Access the dashboard:

```text
http://localhost:3000
```

### 5. Configure the AI Agent

Navigate to the AI agent directory:

```bash
cd aiagent
```

Install its dependencies using the provided requirements file, configure the required credentials, and run the supported CLI entry point.

> **Note:** The AI agent may require Windows Event Log permissions and additional configuration depending on the monitoring mode.

## 📖 Documentation

The following guides can be added or maintained as the project documentation evolves.

| Component | Documentation |
|---|---|
| AI Agent | `aiagent/CLI_USER_GUIDE.md` |
| Backend | `server/DEPLOYMENT_GUIDE.md` |
| Database | `aiagent/MONGODB_RETRIEVAL_GUIDE.md` |
| Monitoring | `aiagent/DYNAMIC_MONITORING_GUIDE.md` |

## 🛠️ Development

### Project Structure

```text
log/
│
├── aiagent/
│   ├── cli_tool.py
│   ├── ai_agent.py
│   └── mongodb_service.py
│
├── server/
│   ├── main.py
│   ├── services/
│   └── routers/
│
├── client/
│   ├── app/
│   ├── components/
│   └── hooks/
│
├── LICENSE
└── README.md
```

*Directory and file names above are illustrative; adjust them to match the actual repository.*

### Debug Mode

Run the backend with automatic reloading and detailed logs:

```bash
cd server
uvicorn main:app --reload --log-level debug
```

## 🗺️ Roadmap

### Future Enhancements

- [ ] Multi-platform log support for Linux and macOS.
- [ ] Custom threat detection rules.
- [ ] Advanced anomaly detection.
- [ ] External threat intelligence integrations.
- [ ] SIEM platform integrations.
- [ ] Enhanced incident investigation workflows.
- [ ] Advanced analytics and reporting.

## 🤝 Contributing

Contributions, suggestions, and bug reports are welcome!

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Test your implementation.
5. Submit a pull request.

### Reporting Issues

If you encounter a bug, please [open an issue](https://github.com/Vansh-Rathore-ui/log/issues) with:

- Description of the issue.
- Steps to reproduce.
- Expected and actual behavior.
- Relevant environment information.

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [MITRE ATT&CK](https://attack.mitre.org/) for its cybersecurity knowledge base.
- [AWS Bedrock](https://aws.amazon.com/bedrock/) for embedding capabilities.
- [Google Gemini](https://ai.google.dev/) for AI-powered language processing.
- [ChromaDB](https://www.trychroma.com/) for vector search.
- [FastAPI](https://fastapi.tiangolo.com/) for backend development.
- [Next.js](https://nextjs.org/) for frontend development.

## 🔗 Links

- **GitHub Repository:** [Vansh-Rathore-ui/log](https://github.com/Vansh-Rathore-ui/log)
- **Issues:** [Report a bug or request a feature](https://github.com/Vansh-Rathore-ui/log/issues)
- **Developer:** [Vansh Rathore](https://github.com/Vansh-Rathore-ui)
- **LinkedIn:** [Connect with me](https://linkedin.com/in/vansh-r-918b15275)

---

<div align="center">

**⭐ If you find LogIQ interesting, consider giving the repository a star!**

Built with ❤️ by [Vansh Rathore](https://github.com/Vansh-Rathore-ui)

**LogIQ — Smarter Log Analysis. Better Threat Visibility. Stronger Security. 🛡️**

</div>
