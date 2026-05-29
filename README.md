# Contract Automater

**Enterprise AI-Powered Insurance Contract Analysis Platform**

A Gallagher-approved AI system for automated contract analysis, summarization, weakness identification, and market comparison assessment.

## Compliance Framework

This project adheres to Gallagher's List of Approved AI Models and AI Systems policy. Only **GPT-4o** (OpenAI) is authorized for use with Gallagher information.

### Key Requirements
- ✅ Approved AI Model: **GPT-4o**
- ✅ Data Governance: Encrypted storage and transmission
- ✅ Audit Logging: All AI interactions logged
- ✅ Access Control: Role-based access control (RBAC)
- ✅ Private Deployment: Internal use only

## Project Structure

```
Contract-Automater/
├── docs/
│   ├── AI_COMPLIANCE.md          # AI policy compliance guidelines
│   ├── ARCHITECTURE.md            # System design documentation
│   └── API_REFERENCE.md           # API documentation
├── src/
│   ├── backend/                   # Flask/FastAPI backend
│   ├── frontend/                  # React frontend
│   ├── services/                  # AI integration services
│   └── utils/                     # Utility functions
├── config/
│   ├── ai_policy.yaml             # AI policy enforcement
│   ├── environment.example        # Environment template
│   └── logging.yaml               # Audit logging configuration
├── database/
│   ├── migrations/                # Database migrations
│   └── schemas/                   # Database schemas
├── tests/
│   ├── unit/                      # Unit tests
│   ├── integration/               # Integration tests
│   └── compliance/                # Compliance validation tests
├── .env.example                   # Environment variables template
├── docker-compose.yml             # Docker containerization
├── requirements.txt               # Python dependencies
└── .gitignore                     # Git ignore rules
```

## Quick Start

1. Clone the repository
2. Copy `.env.example` to `.env` and configure
3. Review `docs/AI_COMPLIANCE.md` for policy requirements
4. Run: `docker-compose up`

## Security & Compliance

- All API calls to GPT-4o are logged and auditable
- Data is encrypted at rest and in transit
- Access is restricted to authorized Gallagher users
- Contract data is never used to train models
- Regular compliance audits required

## Features

- 📄 **Contract Upload & Parsing**: PDF/DOCX support
- 🤖 **AI-Powered Summarization**: GPT-4o analysis
- ⚠️ **Weakness Detection**: Risk identification
- 📊 **Market Comparison**: Industry benchmark analysis
- 💾 **Contract Storage**: Encrypted database
- 📈 **Analytics Dashboard**: Historical analysis
- 🔐 **Audit Trail**: Complete logging

## Development

See [DEVELOPMENT.md](docs/DEVELOPMENT.md) for setup instructions.

## Support

For AI policy questions, contact: [Responsible AI Officer contact]
For technical support, contact: [DevOps contact]
