# MCP-Based Multi-Agent Travel Planner
## Simplified Capstone Project Specification

# Project Goal

Build an AI-powered Travel Planner that:

- Understands user travel requests
- Uses specialized agents
- Connects to tools through MCP
- Retrieves travel information
- Generates itineraries
- Demonstrates modern Agentic AI architecture

---

# What This Capstone Demonstrates

| Capability | Included |
|---|---|
| LangChain | ✅ |
| LangGraph | ✅ |
| MCP | ✅ |
| AI Agents | ✅ |
| Multi-Agent System | ✅ |
| Tool Calling | ✅ |
| RAG | ✅ |
| FastAPI | ✅ |
| Streamlit UI | ✅ |

---

# Simplified Architecture

```text
Streamlit UI
    ↓
FastAPI Backend
    ↓
LangGraph Orchestrator
    ↓
Planner Agent
    ↓
Specialist Agents
    ↓
MCP Host
    ↓
MCP Servers
```

---

# Recommended MCP Servers

## 1. Flights MCP Server

### Tools
- search_flights()
- compare_flights()
- estimate_baggage_cost()
- get_airline_policy()
- suggest_best_flight()

### Implementation
- Mock datasets
- JSON/CSV data
- AI-based recommendations

---

## 2. Hotels MCP Server

### Tools
- search_hotels()
- filter_hotels_by_budget()
- recommend_hotels()
- get_hotel_reviews()
- check_hotel_availability()

### Implementation
- Static datasets
- Budget filtering
- AI recommendations

---

## 3. Weather MCP Server

### Tools
- get_current_weather()
- get_weather_forecast()
- suggest_clothing()
- get_best_travel_dates()
- weather_risk_alerts()

### Implementation
- OpenWeatherMap API
- Rule-based clothing suggestions

---

## 4. Budget MCP Server

### Tools
- estimate_trip_cost()
- currency_conversion()
- budget_breakdown()
- optimize_budget()
- cost_saving_tips()

### Implementation
- Python calculations
- Exchange rate APIs
- LLM-generated savings tips

---

# MCP Host Responsibilities

The MCP Host should:

- Discover tools
- Register tools
- Route tool calls
- Invoke MCP tools
- Maintain logging
- Handle errors

Keep it lightweight and local for training.

---

# AI Agents

## Planner Agent
Responsibilities:
- Understand user request
- Extract constraints
- Delegate tasks

---

## Flight Agent
Responsibilities:
- Search flights
- Compare options
- Select best flight

---

## Hotel Agent
Responsibilities:
- Search hotels
- Filter by budget
- Recommend accommodations

---

## Weather Agent
Responsibilities:
- Retrieve forecast
- Suggest clothing
- Analyze travel weather

---

## Budget Agent
Responsibilities:
- Estimate costs
- Optimize spending
- Provide savings suggestions

---

# LangGraph Workflow

```text
START
  ↓
Planner Agent
  ↓
Parallel Execution
 ├── Flight Agent
 ├── Hotel Agent
 ├── Weather Agent
 └── Budget Agent
  ↓
Aggregator
  ↓
Final Itinerary
  ↓
END
```

---

# Simplified RAG

Use small document collections for:
- Visa policies
- Airline baggage rules
- Travel advisories

## RAG Pipeline

```text
PDFs
 ↓
Chunking
 ↓
Embeddings
 ↓
ChromaDB
 ↓
Retriever
 ↓
LLM
```

---

# Streamlit UI

## Features
- Travel form
- Chat interface
- Results dashboard
- Itinerary display
- Export option

---

# Folder Structure

```text
travel-planner/
│
├── agents/
├── mcp_servers/
├── host/
├── workflows/
├── rag/
├── api/
├── ui/
└── data/
```

---

# Technology Stack

| Component | Technology |
|---|---|
| Language | Python |
| Agents | LangChain |
| Workflow | LangGraph |
| MCP | MCP Python SDK |
| Backend | FastAPI |
| UI | Streamlit |
| Vector DB | ChromaDB |
| LLM | OpenAI GPT-4o-mini |

---

# Suggested Demo Scenario

User Query:

```text
Plan a 5-day Tokyo trip for 2 people under $2500
```

System demonstrates:
- Planner orchestration
- MCP tool calls
- Multi-agent execution
- Weather retrieval
- Budget optimization
- Final itinerary generation

---

# Recommended Timeline

| Phase | Duration |
|---|---|
| Foundation Setup | 1 day |
| MCP Servers | 2 days |
| MCP Host | 1 day |
| Agents | 2 days |
| LangGraph | 1 day |
| RAG | 1 day |
| UI | 1 day |

Total: ~7–10 days

---

# Final Recommendation

This capstone is intentionally simplified while still demonstrating:

- MCP architecture
- Multi-agent systems
- Tool orchestration
- LangGraph workflows
- RAG
- Modern AI engineering concepts

It is ideal for:
- training
- workshops
- portfolio projects
- interviews
- technical demonstrations
