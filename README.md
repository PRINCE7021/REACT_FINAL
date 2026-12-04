# BioGazer — DNA Analysis & Visualization System

[![React](https://img.shields.io/badge/React-18.3.1-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-5.4.8-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![React Router](https://img.shields.io/badge/React_Router-6.27.0-CA4245?style=flat-square&logo=reactrouter&logoColor=white)](https://reactrouter.dev/)
[![Axios](https://img.shields.io/badge/Axios-1.7.7-5A29E4?style=flat-square&logo=axios&logoColor=white)](https://axios-http.com/)
[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://react-final-9ef5.vercel.app/)

BioGazer is a biotech-themed React dashboard that enables researchers to inspect, search, edit, and analyze DNA sequences, visually track nucleotide mutations against reference strands, explore curated gene metadata, and evaluate patient mutation-risk records at scale.

> **Case Study Goal:** *"Create a tool for scientists to view and analyze long strips of genetic code (like DNA) and visually track where changes or mutations have occurred."*

- **Live Deployment:** [https://react-final-9ef5.vercel.app/](https://react-final-9ef5.vercel.app/)
- **Repository:** [https://github.com/PRINCE7021/REACT_FINAL](https://github.com/PRINCE7021/REACT_FINAL)

---

## Table of Contents

- [Features](#-features)
- [Application Routes](#-application-routes)
- [Genetics & Risk Logic](#-genetics--risk-logic)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Documentation & Notes](#-documentation--notes)
- [Author](#-author)

---

## Features

- **Lab Overview Dashboard (`/`)**
  - Displays live summary stat cards for total DNA sequences (`40` sequences across `5` organisms), total registered patients (`1,200`), total recorded mutations, and Low/Medium/High risk distribution.
  - Previews a featured DNA strand (`180` bp slice) and highlights high-risk patient entries.
- **Color-Coded DNA Viewer & Gene Edit System (`/viewer`)**
  - **Sequence Organizer:** Search the 40-sequence library by name, ID, or gene tag; filter by gene (`BRCA1`, `BRCA2`, `TP53`, `EGFR`, `KRAS`, `PTEN`, `APOE`, `CFTR`, `MTHFR`, `HBB`); and sort by name, base-pair length, or mutation count.
  - **Visual Strand & Diff Inspector:** Color-coded monospace nucleotide viewer with in-sequence motif search (e.g., `ATG`), live **GC content (%)** calculation, base-pair length tracking, and positional mutation diff highlighting against the original reference strand.
  - **Strict Validation & Undo/Redo Editor:** Strips whitespace, normalizes case, rejects any character outside `A`, `T`, `G`, `C` with inline character error messages, and commits valid edits to a step-by-step **Undo / Redo** history stack with toast notifications.
- **Scalable Patient Records Registry (`/patients`)**
  - Manages `1,200` deterministically generated patient records (`PT-00001` to `PT-01200`) linked to DNA sequence IDs (`SEQ-0001` to `SEQ-0040`).
  - Supports instant search (by patient name, patient ID, or DNA ID), risk-level and gender filters, multi-column sorting, and client-side pagination (`25` records per page).
- **Smart Gene Search (`/gene-search`)**
  - Real-time search across `10` clinically significant genes (`BRCA1`, `BRCA2`, `TP53`, `EGFR`, `KRAS`, `PTEN`, `APOE`, `CFTR`, `MTHFR`, `HBB`) with inline `<mark>` match highlighting.
  - Enriches selected genes with live human gene summaries from the [MyGene.info API](https://mygene.info/v3) via Axios (`5000ms` timeout), falling back seamlessly to bundled local data when offline.
- **Mutation Risk Calculator (`/risk-calculator`)**
  - Evaluates numeric mutation counts against clinical threshold rules and outputs a color-coded `Low`, `Medium`, or `High` risk badge with follow-up guidance.
- **Study Settings Hub (`/settings`)**
  - Global preferences managed via React Context (`AppContext`) and persisted in `localStorage` (`biogazer_settings_v1`): **Light / Dark** theme switching, notification alerts toggle, and DNA sequence display length (`30`, `45`, `60`, or `90` bases/row).

---

## Application Routes

| Route | Page Component | Purpose |
| :--- | :--- | :--- |
| `/` | `src/pages/Home.jsx` | Lab overview dashboard, KPI cards, featured DNA strand, high-risk patients |
| `/viewer` | `src/pages/DNAViewer.jsx` | Sequence organizer, color-coded DNA viewer, diff tracking, Undo/Redo editor |
| `/patients` | `src/pages/Patients.jsx` | Paginated 1,200-patient registry with search, filters, and sorting |
| `/gene-search` | `src/pages/GeneSearch.jsx` | Curated gene index with live MyGene.info API enrichment and local fallback |
| `/risk-calculator` | `src/pages/RiskCalculator.jsx` | Interactive clinical mutation risk estimator |
| `/settings` | `src/pages/Settings.jsx` | Persisted workspace theme, alert, and sequence-width preferences |
| `*` | `src/pages/Home.jsx` | Fallback redirect to Dashboard |

---

## Genetics & Risk Logic

Implemented in [`src/services/dnaService.js`](src/services/dnaService.js):

### Nucleotide Color Mapping

| Base | Name | Color | Hex |
| :---: | :--- | :--- | :--- |
| `A` | Adenine | Green | `#22c55e` |
| `T` | Thymine | Red | `#ef4444` |
| `G` | Guanine | Blue | `#3b82f6` |
| `C` | Cytosine | Yellow | `#eab308` |

### Mutation & Risk Rules

- **Mutation Counting (`countMutations`):** Compares original and edited strands index-by-index across `max(original.length, edited.length)` positions (length mismatches count as mutations).
- **GC Content (`gcContent`):** Calculates percentage of `G` and `C` bases rounded to one decimal place.
- **Clinical Risk Thresholds (`getRiskLevel`):**
  - `0–2` mutations → **Low Risk** (`#22c55e`)
  - `3–5` mutations → **Medium Risk** (`#eab308`)
  - `6+` mutations → **High Risk** (`#ef4444`)

---

## Tech Stack

| Category | Technology | Version |
| :--- | :--- | :--- |
| **UI Library** | React | `^18.3.1` |
| **DOM Renderer** | React DOM | `^18.3.1` |
| **Routing** | React Router DOM | `^6.27.0` |
| **HTTP Client** | Axios | `^1.7.7` |
| **Build Tool** | Vite (`@vitejs/plugin-react`) | `^5.4.8` / `^4.3.2` |
| **Styling** | Custom CSS (`src/index.css`) with `[data-theme]` CSS variables | — |
| **Fonts** | Space Grotesk, Inter, JetBrains Mono (Google Fonts) | — |

---

## Project Structure

```text
REACT_FINAL/
├── documentation/
│   └── REACT_FINAL REPORT (1).pdf    # Project report PDF
├── src/
│   ├── assets/                       # Static assets directory
│   ├── components/
│   │   ├── DNAStrand.jsx             # Color-coded nucleotide grid with diff & search highlight
│   │   ├── EmptyState.jsx            # Empty search/selection fallback UI
│   │   ├── Layout.jsx                # Page shell combining Sidebar, Navbar, and Toast
│   │   ├── Loader.jsx                # Loading indicator component
│   │   ├── Navbar.jsx                # Top header bar with theme toggle
│   │   ├── Pagination.jsx            # Page controls for large tables
│   │   ├── PatientTable.jsx          # Tabular patient registry view
│   │   ├── RiskBadge.jsx             # Color-coded Low/Medium/High badge
│   │   ├── Sidebar.jsx               # Primary route navigation sidebar
│   │   └── StatCard.jsx              # Dashboard KPI card component
│   ├── context/
│   │   └── AppContext.jsx            # Global settings (theme, notifications, sequenceLength) & toast state
│   ├── data/
│   │   ├── dnaSequences.js           # 40 deterministically generated DNA sequences across 5 organisms
│   │   ├── genes.js                  # 10 curated clinical genes + searchGenes() helper
│   │   └── patients.js               # 1,200 seeded patient records linked to sequence IDs
│   ├── pages/
│   │   ├── DNAViewer.jsx
│   │   ├── GeneSearch.jsx
│   │   ├── Home.jsx
│   │   ├── Patients.jsx
│   │   ├── RiskCalculator.jsx
│   │   └── Settings.jsx
│   ├── services/
│   │   ├── api.js                    # Axios client for MyGene.info with local fallback
│   │   └── dnaService.js             # Validation, mutation diffing, risk scoring, GC content
│   ├── App.jsx                       # Route definitions
│   ├── index.css                     # Design tokens, dark/light themes, layout styles
│   └── main.jsx                      # React root mount with BrowserRouter & AppProvider
├── index.html                        # HTML entry point & Google Fonts
├── package.json                      # Dependencies and npm scripts
├── package-lock.json                 # Locked dependency tree
├── vite.config.js                    # Vite dev server (port 5173) & build config
└── README.md
```

---

## Getting Started

### Prerequisites

- **Node.js** `18+` and **npm**

### Local Setup

```bash
# 1. Clone the repository
git clone https://github.com/PRINCE7021/REACT_FINAL.git
cd REACT_FINAL

# 2. Install dependencies
npm install

# 3. Start the Vite development server (opens http://localhost:5173)
npm run dev
```

### Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts the Vite development server on port `5173` |
| `npm run build` | Builds the production bundle into `dist/` |
| `npm run preview` | Previews the production `dist/` build locally |

---

## Documentation & Notes

- A detailed academic project report is included at [`documentation/REACT_FINAL REPORT (1).pdf`](documentation/REACT_FINAL%20REPORT%20%281%29.pdf).
- All patient records and DNA sequences in `src/data/` are **synthetically generated** using seeded PRNG (`mulberry32`) for demonstration and contain no real clinical or patient data.

---

## Author

**Prince Singh** — [@PRINCE7021](https://github.com/PRINCE7021)
