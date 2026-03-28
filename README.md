# OmniGraph AI
**The AI-Powered Global Ontology & Intelligence Engine**

## 1. Executive Summary
OmniGraph AI is a next-generation intelligence platform designed to ingest, understand, and synthesize fragmented global data into a single, continuously updating **Knowledge Graph**. Built specifically to solve the "Global Ontology Engine" problem statement for Domain 2 (Digital Democracy), this system moves beyond the limitations of traditional, static AI models. 

By utilizing the continuous-learning **BDH (Baby Dragon Hatchling)** neural architecture concept, OmniGraph AI actively maps the hidden chain-reactions between geopolitics, economics, defense, and climate, providing Indian decision-makers with a proactive national advantage.

### The Core Truth
This system is **NOT** a massive “one magical AI model” chatbot. It is a **multi-layer reasoning system**:
👉 You **NEVER** let AI make assumptions.
👉 AI only **extracts facts**.
👉 Mathematics **makes predictions**.

## 2. System Architecture
OmniGraph AI is a **Neuro-Symbolic Architecture** that combines Neural networks (to understand text) with Symbolic logic (to execute math).

### Layered Intelligence Stack
```
[ DATA STREAMS (GDELT / NewsAPI) ]
        ↓
[ FACT EXTRACTION (Local LLM / NLP) ]
        ↓
[ STRUCTURED EVENT STORE ]
        ↓
[ CAUSAL GRAPH (Neo4j) ]
        ↓
[ BDH ADAPTIVE LEARNING LAYER (Hebbian Updates) ]
        ↓
[ REASONING ENGINE (Bayesian + Graph Traversal) ]
        ↓
[ SCENARIO GENERATOR (Monte Carlo) ]
        ↓
[ FASTAPI BACKEND → NEXT.JS DASHBOARD ]
```

### Why Transformers Fail (And BDH Succeeds)
Transformers (like GPT-4, Claude) fail as ontology engines because:
1. **Frozen Weights**: They can't learn continuously without offline retraining.
2. **Context Window Limits**: They have finite memory (O(N^2) scaling limit).
3. **Flat Token Prediction**: They don't natively understand 3D scale-free graph topologies.

**BDH Advantage**: OmniGraph AI acts as a living nervous system. Data continuously updates the *connections* (synapses) in the causal graph dynamically with zero downtime.

## 3. The 4 Core Engines

### 1. Perception Engine (Fact Extraction)
Converts raw global news text into structured JSON logic.
- **Tech**: Ollama (Local LLaMA/Qwen)
- **Role**: AI extracts `entity, action, target, sector, severity` without guessing or hallucinating predictions.

### 2. Memory Engine (Causal Graph)
Stores entities and relationships cleanly.
- **Tech**: Neo4j Graph Database
- **Role**: Stores `Nodes` (Events/Entities) and `Edges` (Impacts, Weights, Delays).

### 3. BDH Layer (Dynamic Learning)
The true adaptive intelligence of OmniGraph AI. It implements **Hebbian Learning**.
- **Math**: `Δw_ij = η * x_i * x_j`
- If two nodes ACTIVATE together (e.g., Flood + Supply Chain Issue), their connection weight increases. If they don't, it decays. The graph dynamically maps reality in real-time.

### 4. Reasoning & Simulation Engines
Computes the multi-step multi-scenario futures based on probability math, not black-box guesses.
- **Reasoning**: Bayesian inference + Breadth-First-Search along graph paths.
- **Simulation**: Monte Carlo methods to test 1,000 parallel paths and output a probability distribution (Scenario Matrix).

## 4. Engineering & Setup Guide

### Tech Stack
- **Graph Database**: Neo4j (Free Tier / Local Desktop)
- **LLM Engine**: Ollama (Running local open weights)
- **Backend Logic**: Python (FastAPI, Langchain, PyTorch Geometry concepts)
- **Frontend Dashboard**: React / Next.js, Three.js (for graph rendering), Tailwind CSS

### Prerequisites
1. [Install Node.js 18+ & npm](https://nodejs.org/)
2. [Install Python 3.10+](https://www.python.org/)
3. [Install Neo4j Desktop](https://neo4j.com/download/) (Ensure a local database is running)
4. [Install Ollama](https://ollama.com/) (Run `ollama run llama3` to pre-download model)

### Local Setup Instructions

**1. Clone the project**
```bash
git clone <repository_url> OmniGraph_AI
cd OmniGraph_AI
```

**2. Setup Backend**
```bash
cd backend
python -m venv venv
# Activate venv on Windows:
venv\Scripts\activate
# Activate venv on Mac/Linux:
source venv/bin/activate

pip install -r requirements.txt
```

**3. Configure Environment Variables**
Copy the `.env.example` in the root to `.env` inside `backend/` and `frontend/` appropriately.
```ini
NEO4J_URI=bolt://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=password
OLLAMA_MODEL=llama3
```

**4. Start Backend Server**
```bash
uvicorn api.main:app --reload --port 8000
```
Swagger UI available at `http://localhost:8000/docs`

**5. Setup Frontend**
```bash
cd frontend
npm install
npm run dev
```
Dashboard available at `http://localhost:3000`

## 5. System Workflow Example
**Input:** "Floods disrupt rice production in India"

1. **Extraction (LLM)**: Identifies `[India_Rice_Production] --(Disruption)--> [Agriculture]`
2. **BDH Update**: Modifies synaptic weights connecting Floods, Rice, and Supply based on historical co-occurrence.
3. **Graph Memory**: Upserts into Neo4j.
4. **Reasoning Engine**: Traverses graph: `Flood → Rice Supply ↓ → Food Prices ↑ → Inflation ↑`
5. **Simulation (Monte Carlo)**: Outputs top scenarios:
   - Scenario A (78%): Food inflation rises.
   - Scenario B (15%): Govt subsidy stabilizes.
   - Scenario C (7%): Supply chain collapse.
6. **Dashboard Output**: Real-time causal ripple rendered in Next.js + Three.js to stakeholders.

---
**OmniGraph AI: Built for absolute information superiority.**
