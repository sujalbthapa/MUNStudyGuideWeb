# BRMUN 2026: Knowledge Graph & Project Architecture

This document serves as a comprehensive knowledge graph and architectural guide for the BRMUN (Model United Nations) platform. It maps the relationships between the frontend dashboard, backend intelligence services, and the domain-specific documentation.

## Core System Architecture

```mermaid
graph TD
    subgraph "Frontend (React + Vite)"
        D[UNSC Dashboard] --> C[Conflicts Mapping]
        D --> R[Rules & Law Library]
        D --> B[Diplomatic Blocs]
        D --> IA[AI Intel Advisor]
    end

    subgraph "Backend (Express.js)"
        S[Research Server] --> HF[Hugging Face API]
        S --> CH[Chat Service]
        S --> AS[Analyze Service]
    end

    subgraph "Knowledge Base"
        PDF[MUN Format PDFs]
        ROP[Rules of Procedure]
        MOCK[Tactical Mock Data]
    end

    IA -- API Calls --> S
    D -- Consumes --> MOCK
    R -- References --> PDF
    R -- References --> ROP
    HF -- Model: Qwen2.5-72B --> AS
```

## 1. Primary Nodes (Entities)

### 🛰️ UNSC Portal (Frontend)
- **Path**: `/frontend`
- **Role**: The primary interface for delegates. Provides tactical briefings, conflict maps, and legal resources.
- **Tech Stack**: React 19, Vite, Tailwind CSS 4, Framer Motion, Lucide-React.
- **Key Routes**:
  - `/`: Welcome dashboard and briefing nodes.
  - `/conflicts`: Active conflict mapping and situational analysis.
  - `/matrix`: Committee and nation assignments.
  - `/study`: Research guidelines and study guides.

### 🧠 Aggregated Research Server (Backend)
- **Path**: `/backend`
- **Role**: Provides AI-driven geopolitical analysis and chat capabilities.
- **Tech Stack**: Express.js, Axios, Dotenv.
- **Endpoints**:
  - `POST /api/chat`: General AI assistant proxy.
  - `POST /api/analyze`: Specialized "Strategic Research Advisor" for geopolitical and legal analysis.

### 📜 Document Repository
- **Paths**: `/Documentations`, `/ROPs`
- **Role**: Static PDF resources for MUN procedures (Resolutions, Working Papers, etc.).
- **Content**:
  - `Resolution-Format.pdf`
  - `OfficialROPs.pdf`
  - `UNSC_StudyGuide_MiddleEast_2026.md.pdf`

### 🗺️ Tactical Intelligence Data
- **Path**: `frontend/src/data/mockData.js`
- **Role**: Ground-truth data for the 2026 Middle East simulation, including conflict intensity, involved nations, and historical context.

## 2. Relationships (Edges)

- **Frontend → Backend**: Components like `IntelAdvisor.jsx` and `IntelligenceCenter.jsx` send POST requests to the backend for real-time AI analysis.
- **Backend → Hugging Face**: The backend acts as a secure proxy, providing a "Strategic Research Advisor" persona via the Qwen2.5-72B-Instruct model.
- **Frontend → Knowledge Base**: The UI dynamically renders conflict data from `mockData.js` and provides links to procedure PDFs.
- **Data Processing → Knowledge Base**: Python scripts in `backend/data_processing/` (e.g., `audit_links.py`) are used to maintain the integrity of external research links.

## 3. Simulation Context (Metadata)

- **Simulation Year**: 2026
- **Primary Agenda**: The Situation in the Middle East.
- **P5 Members**: China, France, Russian Federation, United Kingdom, United States.
- **AI Persona**: UN Security Council Strategic Research Advisor (High-level research bureau tone).

### 📍 Key Simulation Fronts
| Front | Conflict Type | Status | Involved Nations |
|-------|---------------|--------|------------------|
| **Iran-Israel War** | Direct State-on-State | Strategic Ceasefire | Israel, Iran, USA |
| **Lebanon Front** | Hybrid / Non-state Actor | High Intensity | Israel, Lebanon, Iran |
| **Gaza Strip** | Urban Warfare | Humanitarian Crisis | Israel, Palestine |
| **Proxy Theatres** | Asymmetric Warfare | Escalating | USA, UK, Yemen, Iran |
| **Syrian Civil War** | Multilateral Conflict | Frozen Front | Syria, Russia, Iran, Israel |

## 4. Development & Workflow

- **Local Development**:
  - Frontend: `npm run dev` (Port 5173)
  - Backend: `npm run server` (Port 5000)
- **Environment Variables**:
  - `HF_API_KEY`: Required for Hugging Face API access.
  - `PORT`: Server port (default 5000).

---

*This GEMINI.md is intended for use within the project and as a structured context for external LLMs to understand the BRMUN ecosystem.*
