
---

### 2. RightsLocker
*This README emphasizes your focus on security, PII handling, and complex system architecture.*

```markdown
# 🔒 RightsLocker

[![Java](https://img.shields.io/badge/Java-21-orange.svg)](https://www.java.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue.svg)](https://www.typescriptlang.org/)
[![Docker](https://img.shields.io/badge/Docker-Ready-blue.svg)](https://www.docker.com/)

**Privacy-First, Court-Ready Evidence Integrity Platform**

## 📖 About
RightsLocker is a secure platform designed to preserve the integrity and chain of custody for sensitive photo and video evidence. It provides a structured pipeline for legal and investigative workflows: **Capture → Verify → Redact → Immutable Retention → Controlled Sharing → Audit**.

## ✨ Key Features
- **Cryptographic Verification**: Computes and stores cryptographic hashes of uploaded media to ensure evidence integrity.
- **Secure Redaction Workflow**: Tools to generate redacted derivatives of media, ensuring PII is protected before controlled sharing.
- **Chain of Custody Logging**: Immutable audit trails tracking every access, modification, and sharing event.
- **Strict Access Control**: JWT-based authentication and least-privilege role management.

## 🛠️ Tech Stack
- **Backend**: Java, Spring Boot, Spring Security
- **Frontend**: TypeScript, Angular, HTML5/CSS3
- **Database**: PostgreSQL (with strict PII handling and encryption at rest)
- **Storage**: AWS S3 (Planned/Configurable)
- **Infrastructure**: Docker, Nginx

## 🚀 Getting Started (Local Development)

### Prerequisites
- Docker & Docker Compose
- Java 21 & Node.js 20+

### Quick Start
1. Clone the repository:
   ```bash
   git clone https://github.com/twinturnaders/RightsLocker.git
   cd RightsLocker
