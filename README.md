<div align="center">
  <h1>🌍 TravelBrain — Multi-Agent AI Travel Planner</h1>
  <p><strong>An Autonomous LangGraph & Model Context Protocol (MCP) Travel Intelligence Platform</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.11" />
    <img src="https://img.shields.io/badge/FastAPI-0.141+-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
    <img src="https://img.shields.io/badge/LangGraph-Multi--Agent-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangGraph" />
    <img src="https://img.shields.io/badge/MCP-Model_Context_Protocol-6E56CF?style=for-the-badge" alt="MCP" />
    <img src="https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
    <img src="https://img.shields.io/badge/Redis-7-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
    <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
    <img src="https://img.shields.io/badge/License-GPLv3-blue.svg?style=for-the-badge" alt="License" />
  </p>

  <p>
    <a href="#-the-problem--solution">Problem & Solution</a> •
    <a href="#-multi-agent-architecture">Multi-Agent Architecture</a> •
    <a href="#-key-engineering-highlights">Engineering Highlights</a> •
    <a href="#-tech-stack">Tech Stack</a> •
    <a href="#-getting-started">Getting Started</a>
  </p>
</div>

---

## 🎯 The Problem & Solution

**The Problem:** Planning an end-to-end trip requires manually cross-referencing fragmented sources—checking airport routes and airlines, comparing hotels within budget, verifying destination weather forecasts, and assembling a realistic day-by-day schedule. Single-prompt LLM wrappers fail here because they lack live travel tool access, lose multi-turn trip state, and suffer from high latency on repeated external lookups.

**The Solution:** **TravelBrain** is a production-grade **multi-agent AI travel orchestration system** built with **LangGraph** and the **Model Context Protocol (MCP)**. Users describe their trip in natural language (or via a guided interactive trip builder), and a sequential pipeline of specialized AI agents queries live flight, hotel, and weather MCP servers to synthesize an actionable itinerary, budget breakdown, and persistent conversation thread.

---

## 🧠 Multi-Agent Architecture

TravelBrain orchestrates five specialized nodes over a shared `TravelState` graph backed by PostgreSQL checkpointing:

```text
User Prompt ──▶ [ Flight Agent ] ──▶ [ Hotel Agent ] ──▶ [ Weather Agent ] ──▶ [ Itinerary Agent ] ──▶ [ Final Agent ] ──▶ Structured Plan
                      │                    │                     │
              AviationStack MCP      Tavily Remote MCP    Custom FastMCP Server
                 (Local stdio)       (Streamable HTTP)       (OpenWeather API)
