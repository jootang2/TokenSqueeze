# TokenSqueeze

This is a basic README file for the TokenSqueeze project.

## Project Setup

Instructions for setting up the project will go here.

## Usage

Instructions for using the project will go here.

## Contributing

Guidelines for contributing will go here.

## License

Information about the license will go here.

---
## Project Overview

*   **Service Name:** TokenSqueeze (토큰스퀴즈)
*   **Slogan:** Your AI's Favorite Diet
*   **Core Concept:** B2A (Business to AI) 데이터 최적화 게이트웨이

## Business Goals & Value Proposition

*   **Core Value:** AI 운영 비용 절감, 데이터 처리 속도 및 정확도 향상

## Problem Definition (Pain Points)

*   **Pain Point 1:** 웹 데이터 크롤링 시 불필요한 토큰 소비로 인한 비용 발생
*   **Pain Point 2:** 너무 긴 컨텍스트 입력으로 인한 AI의 환각(Hallucination) 현상
*   **Pain Point 3:** 매번 바뀌는 웹 구조에 따른 크롤링 코드 유지보수의 어려움

## Solutions

*   **Solution 1:** LLM 기반 시맨틱 필터링: AI에 필요한 정보만 골라내어 압축
*   **Solution 2:** JSON/Markdown 표준화: AI 모델이 즉시 이해하는 규격 제공
*   **Solution 3:** 비용 대시보드: 절감된 토큰 수치와 비용을 실시간 시각화

## Key Features (MVP)

*   **Feature 1:** URL 기반 AI 최적화 데이터 추출 API (The Squeezer)
*   **Feature 2:** 원본 vs 압축 데이터 토큰 비교 시뮬레이터
*   **Feature 3:** API Key 관리 및 사용량 트래킹 대시보드
*   **Feature 4 (Expansion):** AI 에이전트 간 '인계용' 메모리 스토리지 (Hand-over)

## Technical Details

### Target Users

*   AI 에이전트 개발자, SaaS 스타트업, 데이터 엔지니어

### Revenue Model

*   사용량 기반 과금 (Pay-as-you-go) 또는 월 구독형 API

### Modules

| Module Name             | Core Function                      | Detailed Description                                                                                             | Technology / Notes                                                                                                      |
| :---------------------- | :--------------------------------- | :--------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------- |
| **1. API Gateway**      | Data Request & Response Handling   | Handles user URL requests, processes them, and returns results in a structured JSON format (POST /v1/squeeze). Validates requests (URL, Mode) and structures responses. | Python (FastAPI), Pydantic (Data Validation), Uvicorn (WAS)                                                             |
| &nbsp;&nbsp;&nbsp;Request | Input Parameters                   | `target_url` (address), `mode` (compression: lite/deep), `output_format` (json/md) - Required Inputs.             |                                                                                                                         |
| &nbsp;&nbsp;&nbsp;Response| Response Data                      | Original/compressed token count, reduction rate, compressed data body in JSON. Real-time response.             |                                                                                                                         |
| &nbsp;&nbsp;&nbsp;Cache Logic| Caching Engine                     | For identical URL requests, retrieves previous results from DB for immediate return, saving costs.             | Redis (Key-Value Store)                                                                                                 |
| **2. Squeeze Logic**    | Data Compression Engine (Core)     | Web data crawling → Unnecessary element removal (HTML/Script) → LLM analysis → Structuring. Crawl → Extract text → AI compress → JSON conversion pipeline. | Playwright/BS4, LLM API; Playwright (Browser Control), Trafilatura (Web Text Extraction Optimization)                     |
| &nbsp;&nbsp;&nbsp;Fetch/Sanitize | Initial Noise Removal            | Connects via headless browser, removes tags like styles, scripts, ads.                                           | Data Refinement                                                                                                         |
| &nbsp;&nbsp;&nbsp;Filtering | LLM-based Intelligent Compression  | Summarizes/structures text into a format optimal for AI agents, selecting only essential information.            | Cost-effective LLM utilization; OpenAI API (gpt-4o-mini recommended), LiteLLM (Model Flexibility)                         |
| **3. Management Dashboard** | Operations & Management Console    | Web interface for service administrators/users. API Key issuance, usage statistics dashboard, cost saving reports. | React / Next.js; Next.js (Frontend), Tailwind CSS, Shadcn UI                                                            |
| &nbsp;&nbsp;&nbsp;API Key Management | Key Management System            | API Key creation, issuance, re-issuance, deletion.                                                               | PostgreSQL, SQLAlchemy (ORM), JWT (Authentication)                                                                      |
| &nbsp;&nbsp;&nbsp;Analytics| Token Saving Visualization         | Graph of cost difference between original vs compressed data, total savings statistics, call history. Visualizes monthly/daily token reduction rates and API call volumes. | Data Visualization; Recharts (Data Visualization Library)                                                               |