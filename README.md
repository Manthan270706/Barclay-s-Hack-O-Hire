# 🏦 SAR Narrative Generator with Audit Trail

Automated Suspicious Activity Report (SAR) generation for banking compliance teams, built for the **Barclays 2026 Hackathon**.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Python](https://img.shields.io/badge/python-3.10+-green.svg)
![Status](https://img.shields.io/badge/status-prototype-orange.svg)

---

## 🎯 Problem Statement

Banks must file thousands of Suspicious Activity Reports (SARs) annually under PMLA 2002. Each SAR takes **5-6 hours** to draft manually, creating severe operational bottlenecks. Current systems are reactive, inconsistent, and lack explainability.

**Our Solution:** AI-powered SAR narrative generation that reduces drafting time to **<5 minutes** while maintaining full regulatory compliance and auditability.

---

## ✨ Key Features

### 🤖 **AI-Powered Generation**
- Local LLM (Llama 3.1 8B) for narrative generation
- Zero external data transfer - fully offline operation
- Regulatory-grounded via RAG (Retrieval Augmented Generation)

### 🔍 **Complete Audit Trail**
- Every decision step logged and explainable
- Full transparency for regulatory scrutiny
- Meets PMLA compliance requirements for automated systems

### 📊 **Risk Scoring**
- Severity-weighted red flag detection
- 7 rule-based pattern detectors
- Explainable risk calculation

### 🎯 **Typology Classification**
- Automatic classification into PMLA/FATF typologies
- Structuring, Layering, Trade-Based Laundering detection
- Confidence scoring for each classification

### 👤 **Human-in-the-Loop**
- Analyst review and editing workflow
- Approval gate before filing
- Full audit trail of human modifications

---

## 🏗️ Architecture
```
┌─────────────────────┐
│  Transaction Alert  │ ← From existing TMS
│  (Pre-flagged)      │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Pattern Detection  │ ← 7 rule-based detectors
│  (Red Flag ID)      │    with severity weights
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Risk Scoring       │ ← Weighted severity algorithm
│  (0-100 scale)      │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Typology           │ ← Keyword matching against
│  Classification     │    PMLA/FATF definitions
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  RAG Retrieval      │ ← ChromaDB vector store
│  (Regulatory Docs)  │    with 10 guidance documents
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  LLM Generation     │ ← Llama 3.1 8B (local)
│  (SAR Narrative)    │    + structured prompting
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Audit Trail Logger │ ← LangChain callbacks
│  (Full Traceability)│    log every step
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Streamlit UI       │ ← Analyst review
│  (Human Review)     │    & approval workflow
└─────────────────────┘
```

---

## 🚀 Quick Start

### Prerequisites
- Python 3.10+
- 8GB RAM minimum
- Ollama installed ([ollama.ai](https://ollama.ai))

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/YOUR_USERNAME/sar-generator.git
cd sar-generator
```

2. **Create virtual environment**
```bash
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

4. **Pull LLM model**
```bash
ollama pull llama3.1:8b
```

5. **Setup vector store**
```bash
python src/sar_engine/vector_store.py
```

6. **Run application**
```bash
streamlit run ui/app.py
```

Application will open at `http://localhost:8501`

---

## 📖 Usage

### 1. Load Alert Case
- Select a pre-flagged alert from the sidebar
- Review transaction details and pre-identified red flags

### 2. Generate SAR
- Click "Generate SAR Narrative"
- System analyzes patterns, classifies typology, retrieves regulatory context
- Generates compliant narrative in ~10-15 seconds

### 3. Review & Approve
- Review generated narrative
- Edit if needed (changes are logged)
- Click "Approve & Submit" to queue for FIU-IND filing

### 4. Audit Trail
- Expand audit trail steps to see full decision reasoning
- Export audit trail as JSON for regulatory records

---

## 🧪 Test Cases

The system includes 4 synthetic test cases:

1. **Structuring (Smurfing):** 12 cash deposits below ₹10L threshold
2. **Layering:** 47 inbound transfers followed by immediate international wire
3. **Trade-Based Laundering:** Over-invoiced import with value discrepancy
4. **Normal Activity:** Legitimate business transactions (control case)

---

## 📊 Impact Metrics

### Time Savings
- **Manual Process:** 5-6 hours per SAR
- **AI-Assisted:** 2-5 minutes per SAR
- **Reduction:** 98% time savings

### Annual Impact (for bank filing 2,000 SARs/year)
- **Time Saved:** ~11,000 hours
- **FTE Impact:** ≈5 analysts freed for higher-value work
- **Cost Savings:** ₹40L+ annually

### Quality Improvements
- **Consistency:** 100% standardized format and language
- **Audit Trail:** Automatic 100% traceability
- **Compliance:** Built-in PMLA 2002 regulatory framing

---

## 🛠️ Tech Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **LLM** | Llama 3.1 8B (Ollama) | Narrative generation (local, offline) |
| **Orchestration** | LangChain | RAG pipeline & prompt management |
| **Vector Store** | ChromaDB | Regulatory document embeddings |
| **Embeddings** | all-MiniLM-L6-v2 | Semantic search for RAG |
| **UI** | Streamlit | Analyst dashboard & workflow |
| **Backend** | Python 3.10+ | Core logic & orchestration |
| **Data** | Pandas, Faker | Synthetic case generation |
| **Visualization** | Plotly | Risk gauge & charts |

---

## 📂 Project Structure
```
sar-generator/
├── data/
│   ├── synthetic/          # Test cases
│   └── templates/          # SAR templates (future)
├── src/
│   ├── data_gen/          # Transaction data generators
│   ├── sar_engine/        # Core SAR generation logic
│   │   ├── constants.py
│   │   ├── pattern_detector.py
│   │   ├── typology_classifier.py
│   │   ├── knowledge_base.py
│   │   ├── vector_store.py
│   │   ├── narrative_generator.py
│   │   └── sar_pipeline.py
│   └── audit/
│       └── audit_trail.py
├── ui/
│   └── app.py             # Streamlit interface
├── tests/                 # Test scripts
├── outputs/               # Generated SARs & audit trails
├── chroma_db/            # Vector store (created on setup)
├── requirements.txt
└── README.md
```

---

## 🔒 Security & Compliance

### Data Privacy
- ✅ All processing happens locally
- ✅ No external API calls
- ✅ Zero data transmission outside environment
- ✅ Synthetic test data only (no real customer data)

### Regulatory Compliance
- ✅ PMLA 2002 compliant
- ✅ FIU-IND reporting standards
- ✅ Full audit trail for regulatory scrutiny
- ✅ Human-in-the-loop approval workflow

### Scope
- ⚠️ **Note:** This system processes alerts **already flagged** by transaction monitoring systems
- ⚠️ It does **not** perform transaction monitoring or alert generation
- ⚠️ It automates the narrative drafting step, not the detection step

---

## 🎓 Hackathon Context

**Event:** Barclays 2026 Hackathon  
**Theme:** Generative and Agentic AI in Banking  
**Problem Statement:** SAR Narrative Generator with Audit Trail

### Key Differentiators
1. **RAG-Grounded:** Retrieves regulatory guidance before generation
2. **Fully Auditable:** Complete transparency into AI reasoning
3. **Severity-Weighted Risk:** Explainable risk scoring algorithm
4. **Banking-Aware:** Built with PMLA/FIU-IND compliance from day one
5. **Production-Thinking:** Human-in-the-loop, role-based access design

---

## 📝 Future Enhancements

- [ ] Fine-tune LLM on historical SAR examples
- [ ] ML-based anomaly detection (complement rule-based)
- [ ] Multi-language support (Hindi, regional languages)
- [ ] Integration APIs for major TMS platforms
- [ ] Advanced analytics dashboard for compliance teams
- [ ] Batch processing for high-volume banks

---

## 👥 Team

[Add your team member names and roles here]

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 🙏 Acknowledgments

- Barclays for hosting the hackathon and problem statement
- Ollama for local LLM infrastructure
- LangChain community for RAG framework
- Financial Intelligence Unit - India (FIU-IND) for regulatory guidance

---

## 📧 Contact

For questions or feedback: [Add contact email]

---

**Built with ❤️ for banking compliance teams**