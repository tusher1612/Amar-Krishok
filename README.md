# Amar-Krishok (আমার কৃষক)

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.120%2B-009688?logo=fastapi&logoColor=white)
![React Native](https://img.shields.io/badge/React%20Native-0.81%20%2F%20Expo%2054-61DAFB?logo=react&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-Beanie%20ODM-47A248?logo=mongodb&logoColor=white)
![LangChain](https://img.shields.io/badge/AI-LangChain%20%7C%20FAISS%20%7C%20EasyOCR-FF6F00)
![Hackathon](https://img.shields.io/badge/SOLVIO%20AI%20Hackathon%202025-Top%20100%20Teams-gold)
![License](https://img.shields.io/badge/Source%20Code-Private%20(Available%20on%20Request)-blue)
[![Project PDF](https://img.shields.io/badge/Project%20Details-Download%20PDF-b91c1c?logo=adobeacrobatreader&logoColor=white)](https://github.com/tusher1612/Amar-Krishok/raw/main/assets/Amar-Krishok-Project-Details.pdf)

**A Bangla-first mobile and AI platform empowering smallholder farmers in Bangladesh with instant crop disease diagnosis, seasonal crop planning, daily government market prices, agronomy Q&A, live weather tracking, and medical prescription comprehension.**

> **Repository Notice:** Source code is kept private to protect intellectual property. This public repository serves as a technical overview, architecture showcase, and documentation summary for academic and scholarship review. Full source access can be provided to reviewers upon request.

## Project Details Document (PDF)

- **[View Project Details (PDF)](./assets/Amar-Krishok-Project-Details.pdf)** *(opens in GitHub PDF viewer)*
- **[Download Project Details (PDF)](https://github.com/tusher1612/Amar-Krishok/raw/main/assets/Amar-Krishok-Project-Details.pdf)** *(direct file download — 4-page technical brief with architecture diagram, security controls, and Certificate of Excellence)*

---

## Recognition: Certificate of Excellence

![Certificate of Excellence — SOLVIO AI Hackathon 2025](./assets/certificate.jpg)

- **Competition:** SOLVIO AI Hackathon 2025 *(Presented by Sheba Platform Limited, Powered by SheSTEM)*
- **Award:** Certificate of Excellence — **Top 100 Teams**
- **Awarded To:** Mohammed Fackruddin Tusher
- **Team Name:** Jarvis Rebooted | **Team ID:** 131
- **Date Issued:** November 16, 2025

> *"Recognized as one of the Top 100 teams in the Sheba Platform Limited Hackathon for developing an innovative, functional prototype. Applied full-stack development, problem-solving, coding best practices, and teamwork to deliver a scalable and impactful solution under competitive constraints."*

---

## Overview

**Amar-Krishok** (*আমার কৃষক*, meaning *"My Farmer"*) is an end-to-end digital companion built by **Team Jarvis Rebooted (Team ID: 131)** for the **SOLVIO AI Hackathon 2025** organized by **Sheba Platform Limited** to bridge agricultural, market, and rural healthcare information gaps in Bangladesh.

The system pairs a cross-platform **React Native (Expo)** mobile application with a **Python FastAPI** backend, **MongoDB** persistence, **Retrieval-Augmented Generation (RAG)**, **tool-calling LLM agents**, **multimodal vision diagnosis**, **bilingual OCR**, and **automated government web scraping**. Every farmer-facing response in the app and API is delivered in **Bangla**.

---

## Problem Statement

Smallholder farmers form the backbone of Bangladesh's agricultural economy, yet they routinely lose income and yields due to four interconnected barriers:

1. **Price Asymmetry & Middlemen:** Farmers in rural haats rarely have timely visibility into official daily commodity benchmarks, leaving them vulnerable to intermediary markups.
2. **Delayed Plant Disease Detection:** Agricultural extension officers are scarce at the village level, meaning fungal, bacterial, or pest infections are often identified too late to save the harvest.
3. **Language & Digital Literacy Barriers:** Most agricultural datasets, weather tools, and AI interfaces are English-centric, excluding farmers who only read Bangla.
4. **Medical Prescription Confusion:** Rural patients frequently receive handwritten or English-heavy prescriptions without clear timing schedules, making adherence difficult and follow-up tracking unreliable.

---

## Our Solution and Motivation

Amar-Krishok consolidates essential agronomy, market, and health-comprehension tools into a single **Bangla-localized mobile interface** designed for everyday smartphones:

- **One-Stop Bangla UX:** Navigation tabs (`হোম`, `রোগ`, `বাজার`, `ওষুধ`, `চ্যাটবট`), Bangla numerals, and simple card layouts reduce friction for non-technical users.
- **Grounded AI Instead of Generic Chat:** Rather than relying on unconstrained prompts, the platform combines a **FAISS vector store** over a 1,233-line Bangla agricultural Q&A corpus, a **LangChain tool-calling agent** over 103 Bangladeshi crop records, and **automated image compression** for field photos.
- **Official Public Data Integration:** Daily market prices are pulled directly from the **Trading Corporation of Bangladesh (TCB)** rather than static mock lists.

---

## Key Features

1. **Bangla Plant Disease Diagnosis (`POST /api/v1/plant-disease`)**
   - Farmers capture a leaf/crop photo via camera or gallery (`expo-image-picker`).
   - The backend validates the upload, downscales it to `<= 1024px`, and compresses it to `<= 350 KB` JPEG (`Pillow`) before querying `gemini-2.5-flash` (via OpenRouter) to return Bangla disease identification, causes, and prevention advice. Diagnoses are logged in MongoDB (`plant_disease_history`).

2. **Bangla Agronomy RAG Chatbot (`POST /api/v1/chat`)**
   - Powered by a **FAISS** vector index over a **1,233-line Bangla Q&A knowledge base** embedded with `intfloat/multilingual-e5-base`.
   - Uses Maximum Marginal Relevance (`search_type="mmr"`, `k=5`, `fetch_k=20`) with Groq (`openai/gpt-oss-120b`) to deliver grounded Bangla answers while politely refusing non-agricultural queries. Conversations are logged in MongoDB (`agronomy_chat_history`).

3. **Seasonal Crop Recommendation Agent (`POST /api/v1/crop-planner`)**
   - Uses a **LangChain tool-calling agent** backed by Groq LLM and a structured **103-row Bangladeshi crop calendar dataset** spanning *Kharif 1*, *Rabi*, and *Kharif 2*.
   - Given the current date (`YYYY-MM-DD`), the recommendation tool identifies crops with upcoming transplant windows (looking ahead up to 12 months) and summarizes planting, growth, and harvest timelines in Bangla.

4. **Live Government Commodity Market Prices (`GET /api/v1/products`)**
   - At server startup and on request, a headless **Firefox Selenium** pipeline fetches the latest daily retail price `.xlsx` sheet from the **Trading Corporation of Bangladesh** (`https://tcb.gov.bd/site/view/daily_rmp`), with an automatic today-then-yesterday fallback cache.
   - `pandas` parses price tables, normalizes Bangla Unicode text (`NFC`), and serves searchable min/max price ranges rendered with Bangla digits in the mobile app.

5. **Medical Prescription OCR & Structuring (`POST /api/v1/med/prescription-ocr`)**
   - Farmers upload a prescription image from camera or gallery.
   - A two-stage pipeline extracts bilingual English/Bangla text using **EasyOCR** (`en`, `bn`) and structures medicine names and dosage schedules (`0 + 1 + 1`) in plain Bangla via Groq LLM. *(A health report preview screen is included in the UI; persistent MongoDB storage and doctor-side access are planned in the roadmap.)*

6. **Live GPS Weather Widget**
   - Fetches real-time local temperature and conditions in Bangla from `WeatherAPI` using `expo-location` GPS coordinates every 2 minutes, displaying Bangla city names and day/night icons on the home dashboard.

7. **Mobile-Number JWT Authentication (`/api/v1/auth/*`)**
   - Enforces valid 11-digit Bangladeshi mobile numbers (`^01\d{9}$`), hashes passwords with `bcrypt`, and issues JWT access and refresh tokens persisted on-device via `AsyncStorage`.

---

## System Architecture and Workflow

Amar-Krishok uses a decoupled client-server architecture separating the mobile UI, asynchronous REST API, AI/OCR orchestration, MongoDB persistence, and external data providers.

```mermaid
flowchart TD
    App["Mobile App (React Native / Expo)"]
    Weather["WeatherAPI.com (Live GPS Weather)"]
    API["FastAPI Backend (/api/v1)"]
    Auth["JWT + Bcrypt Auth Layer"]
    Agri["AgricultureAdvisoryService"]
    Chat["ChatService (RAG)"]
    Med["PrescriptionService"]
    Agent["LangChain Crop Agent"]
    DB["MongoDB (users, plant_disease_history, agronomy_chat_history)"]
    FAISS["FAISS Vector DB + multilingual-e5-base"]
    CSV["Agri-Raw-Data.csv (103 Crops)"]
    OpenRouter["OpenRouter / Gemini 2.5 Flash"]
    Groq["Groq API (openai/gpt-oss-120b)"]
    TCB["TCB Portal (tcb.gov.bd) via Selenium"]

    App -->|"GPS Coordinates"| Weather
    App -->|"REST JSON & Multipart + Bearer JWT"| API
    API --> Auth
    API --> Agri
    API --> Chat
    API --> Med
    Agri -->|"Compressed JPEG <=350KB"| OpenRouter
    Agri -->|"Daily Cached .xlsx"| TCB
    Agri --> Agent
    Agent --> CSV
    Agent --> Groq
    Chat --> FAISS
    Chat --> Groq
    Med -->|"EasyOCR (en/bn) Text"| Groq
    API -->|"Motor / Beanie ODM"| DB
```

### Core Request Workflows
1. **Disease Diagnosis:** Mobile picks/captures photo -> `POST /api/v1/plant-disease` -> Pillow resize (`<=1024px`) & JPEG compression (`<=350 KB`) -> Gemini 2.5 Flash -> Bangla diagnosis saved to `plant_disease_history` -> returned to app.
2. **RAG Chat:** User sends Bangla question -> `POST /api/v1/chat` -> `multilingual-e5-base` embeds query -> FAISS MMR retrieves top 5 snippets -> Groq synthesizes Bangla answer -> logged to `agronomy_chat_history`.
3. **TCB Prices:** Server startup (`lifespan`) & `GET /api/v1/products` check today/yesterday `.xlsx` cache -> if absent, headless Firefox Selenium scrapes `tcb.gov.bd` -> Pandas extracts & normalizes Bangla product names and min/max prices.

---

## Tech Stack

| Layer | Technologies Used |
|---|---|
| **Mobile Frontend** | React Native `0.81.5`, React `19.1.0`, Expo `~54.0.22`, Expo Router `~6.0.14`, TypeScript `~5.9.2`, NativeWind `^4.2.1` (Tailwind CSS), `AsyncStorage`, `expo-location`, `expo-image-picker` |
| **Backend Framework** | Python `3.11`, FastAPI `>=0.120.4`, Uvicorn `>=0.38.0`, Pydantic Settings `>=2.11.0`, `uv` |
| **Database & ODM** | MongoDB, Motor `>=3.7.1`, Beanie ODM `>=2.0.0` |
| **Authentication & Security** | PyJWT `>=2.10.1`, OAuth2 Password Bearer, Passlib + `bcrypt==4.3.0` |
| **LLMs & Agents** | LangChain (`langchain`, `langchain-classic`, `langchain-community`), Groq (`langchain-groq`, `openai/gpt-oss-120b`), Gemini (`gemini-2.5-flash` via OpenRouter `langchain-openai`) |
| **RAG & Embeddings** | `faiss-cpu >=1.12.0`, `sentence-transformers >=5.1.1`, `langchain-huggingface` (`intfloat/multilingual-e5-base`) |
| **OCR & Image Processing** | `easyocr >=1.7.2` (`en`, `bn`), PyTorch CPU `>=2.7.0`, Pillow `>=11.0.0` |
| **Scraping & Data** | Selenium `>=4.38.0` (headless Firefox), `requests`, `pandas >=2.3.3`, `openpyxl >=3.1.5`, WeatherAPI |

---

## Architecture Layout (High-Level)

The private codebase follows a modular separation between the Expo mobile client and a layered FastAPI backend:

```text
Amar-Krishok (Private Source Layout)
├── backend/
│   ├── main.py                # FastAPI app factory, CORS, lifespan DB & price-sheet hooks
│   ├── api/                   # REST routers: auth, db_health, agri, med (/api/v1)
│   ├── core/                  # Pydantic settings, Motor/Beanie init, DI, JWT/bcrypt security
│   ├── models/                # Pydantic schemas & Beanie documents (users, history)
│   ├── repository/            # Async MongoDB CRUD repositories
│   ├── services/              # Abstract interfaces & service implementations
│   ├── system_prompts/        # Bangla prompts for disease, crop planner, RAG, prescription
│   ├── utils/                 # Crop agent, Gemini/Groq clients, Selenium scraper, Pillow utils
│   └── data/                  # Bangla Q&A corpus, FAISS index, 103-crop CSV, TCB Excel cache
└── frontend/
    ├── app/(auth)/            # Bangla login & mobile-number registration screens
    ├── app/(tabs)/            # Home (weather), Disease, Market, Medicine (OCR), Chatbot tabs
    ├── app/(screens)/         # Crop Advice & Health Report screens
    └── lib/                   # API clients, action wrappers, Bangla formatting utilities
```

---

## API Endpoints & Database Schema

### REST API Endpoints (Prefix: `/api/v1`)

| Method | Endpoint | Auth | Request | Response |
|---|---|---|---|---|
| `GET` | `/ping` | Public | — | MongoDB connectivity check |
| `POST` | `/auth/signup` | Public | `{username, mobile_number, password}` | Created user profile (`201`) |
| `POST` | `/auth/login` | Public | OAuth2 form (`username` = mobile, `password`) | JWT access & refresh tokens |
| `GET` | `/auth/me` | Bearer | — | Authenticated user profile |
| `GET` | `/products` | Public | — | Daily TCB `{products: [{name, min_price, max_price}]}` |
| `POST` | `/crop-planner` | Public | `{current_date: "YYYY-MM-DD"}` | Bangla crop planting recommendations |
| `POST` | `/plant-disease` | Bearer | `multipart/form-data` (`file`) | Bangla disease diagnosis & prevention |
| `POST` | `/chat` | Bearer | `{message}` | Grounded Bangla agronomy answer |
| `POST` | `/med/prescription-ocr` | Bearer | `multipart/form-data` (`file`) | Structured Bangla dosage schedule |

### MongoDB Collections (Beanie Documents)

- **`users`:** `username` (unique), `mobile_number` (unique, `^01\d{9}$`), `hashed_password` (bcrypt), `is_active`, `is_admin`, `created_at`, `last_login`.
- **`plant_disease_history`:** `user_id`, `filename`, `model_response`, `created_at`.
- **`agronomy_chat_history`:** `user_id`, `user_message`, `model_response`, `created_at`.

---

## Security & Cybersecurity Implementation

Because Amar-Krishok handles user identities, uploaded images, and medical prescriptions, security controls were built directly into the authentication, API, data-validation, and AI layers:

### Implemented Security Controls (Verified in Code)
1. **Salted Password Hashing (`bcrypt`):** User credentials are never stored in plaintext. `passlib` (`CryptContext(schemes=["bcrypt"])`, `bcrypt==4.3.0`) generates per-user salted hashes on registration and performs constant-time verification on login (`backend/core/security.py`).
2. **Stateless JWT Authentication & Token Separation:** Implements OAuth2 Password Flow (`OAuth2PasswordBearer`) using `PyJWT` with environment-configured signing keys (`JWT_SECRET_KEY`, `ALGORITHM`) and explicit UTC `exp` claims separating short-lived access tokens (`type: "access"`) from refresh tokens (`type: "refresh"`).
3. **Zero-Trust Endpoint Authorization & User-Scoped Data Isolation:** Protected endpoints (`/auth/me`, `/plant-disease`, `/chat`, `/med/prescription-ocr`) enforce Bearer token verification via `get_current_user_id`, returning `401 Unauthorized` (`WWW-Authenticate: Bearer`) on expired or tampered tokens. Logged disease diagnoses and chat histories bind strictly to the JWT-extracted `user_id`, preventing client-side ID spoofing.
4. **Strict Input Validation & File-Upload Sanitization:**
   - Pydantic schemas enforce Bangladeshi 11-digit mobile numbers (`^01\d{9}$`), and MongoDB enforces unique indexes on `username` and `mobile_number` to prevent duplicate/colliding accounts.
   - Image upload endpoints reject empty payloads (`400 Bad Request`), validate image MIME types (`image/*`), and re-encode every upload from scratch using Pillow (`Image.open(...).convert("RGB")` -> JPEG `<= 1024px`, `<= 350 KB`), stripping original container metadata and bounding payload size against resource-exhaustion attacks.
5. **AI Prompt Guardrails & PII Minimization:**
   - The RAG chatbot prompt (`AGRI_CHATBOT_GUIDE`) enforces domain scoping and refuses off-topic requests.
   - The prescription OCR prompt (`PRESCRIPTION_STRUCTURED_SUMMARISER`) explicitly instructs the model to omit patient/doctor identifying metadata and extract only medication names and dosing schedules.
6. **Secret Management & Client Session Hygiene:** Backend API keys, database URIs, and JWT secrets are externalized via `pydantic-settings` and `.env` (excluded via `.gitignore`), while the mobile app validates stored `AsyncStorage` tokens against `/auth/me` on launch and purges expired sessions automatically.

### Production Security Hardening Roadmap
- Enforce `token_type == "access"` verification inside `get_current_user_id` so refresh tokens cannot be presented as access tokens.
- Restrict `CORS` `allow_origins` from `["*"]` to trusted application origins and add API rate limiting on `/auth/*` and AI endpoints.
- Proxy external `WeatherAPI` calls through the FastAPI backend so no third-party API key resides in mobile client configs.
- Add role-based access control (RBAC) and encrypted, patient-consented audit trails before enabling Doctor Portal prescription sharing.

---

## Impact and Results

- **Hackathon Achievement:** Selected among the **Top 100 Teams** (Team **Jarvis Rebooted**, Team ID: **131**) at the **SOLVIO AI Hackathon 2025** organized by Sheba Platform Limited (*Certificate of Excellence issued November 16, 2025*).
- **Engineering Scale & Deliverables:**
  - **9 REST endpoints** implemented across authentication, disease diagnosis, RAG chat, crop planning, TCB market prices, prescription OCR, and DB health.
  - **1,233-line** Bangla agronomy Q&A corpus indexed in FAISS.
  - **103** Bangladeshi seasonal crop entries structured across *Kharif 1*, *Rabi*, and *Kharif 2*.
  - **<= 350 KB** image payload ceiling enforced via automated Pillow compression for low-bandwidth rural mobile uploads.
  - **46 commits** delivered across backend and mobile branches (`Nov 3–13, 2025`), with core features completed in a **6-day** hackathon sprint.

---

## Challenges Faced and Solutions

1. **HTTP `402` Prompt-Token Failures on Smartphone Photos:** Raw high-resolution mobile photos exceeded LLM provider token budgets. Solved by building an automated Pillow preprocessing step (`<= 1024px`, iterative JPEG quality `85 -> 50`) capping uploads under `350 KB`.
2. **Inconsistent Single-Pass Prescription Extraction:** Initial single-step VLM JSON extraction proved brittle on mixed Bangla/English handwritten prescriptions. Pivoted to a two-stage pipeline combining **EasyOCR (`en`, `bn`)** for reliable text extraction with **Groq LLM** for strict Bangla dosage formatting.
3. **Weak Bangla Semantic Retrieval:** Initial English-oriented embeddings (`all-MiniLM-L6-v2`) underperformed on Bangla queries; upgraded to `intfloat/multilingual-e5-base` with MMR retrieval (`k=5, fetch_k=20`).
4. **Fragile Government Price Scraping:** Live scraping failed when ChromeDriver was unavailable or before TCB published the day's sheet. Switched to headless Firefox Selenium, normalized `//` URLs, and added a today-then-yesterday Excel cache fallback.
5. **Mobile Asset Bloat:** Replaced heavy unoptimized vector/raster assets with lightweight compressed images to keep mobile bundle sizes responsive.

---

## Future Roadmap

- [ ] Persist extracted prescriptions in MongoDB (`PrescriptionHistory`) and build a role-based **Doctor Portal** for longitudinal patient health tracking.
- [ ] Feed live `WeatherAPI` temperature and humidity data into the crop planner (`Agri-Raw-Data.csv`) and deliver automated weather-based farming tips.
- [ ] Upgrade multimodal disease calls to pass images via native `image_url` attachment blocks rather than JSON-encoded base64 text.
- [ ] Integrate `expo-speech` for Bangla voice readouts to improve accessibility for low-literacy farmers.
- [ ] Harden production security: enforce `type == "access"` claim checks in JWT verification, tighten `CORS` origins, proxy `WeatherAPI` through the backend, and add API rate limiting.

---

## What I Learned

- **Applied Multimodal & RAG Engineering:** Balancing latency, token budgets, and multilingual embeddings (`multilingual-e5-base`) for Bangla NLP and vision tasks.
- **Full-Stack Async Architecture & Application Security:** Designing clean FastAPI Router–Service–Repository boundaries with Motor/Beanie async MongoDB, salted `bcrypt` credential storage, JWT bearer authentication, strict input/file sanitization, and AI prompt guardrails.
- **Defensive Data Pipelines:** Handling real-world messy data—Bangla Unicode normalization (`NFC` + character repairs), headless browser automation fallbacks, and client-side image constraints.
- **Cross-Functional Execution Under Pressure:** Coordinating concurrent backend and mobile sprints to ship a functional, evaluated prototype within competitive hackathon timelines.

---

## License & Source Access

**All Rights Reserved.** The source code for Amar-Krishok is maintained privately and is **not** distributed publicly in this repository. Academic reviewers, scholarship committees, or potential collaborators may request controlled access by contacting the author below.

---

## Author & Contact

- **Name:** Mohammed Fackruddin Tusher
- **Hackathon Team:** Jarvis Rebooted (Team ID: 131)
- **GitHub:** [tusher1612](https://github.com/tusher1612)
- **Email:** [fackruddin.tusher@gmail.com](mailto:fackruddin.tusher@gmail.com) ([Open in Gmail](https://mail.google.com/mail/?view=cm&to=fackruddin.tusher@gmail.com))
- **Portfolio:** [mohammedtusher.com](https://mohammedtusher.com/)
