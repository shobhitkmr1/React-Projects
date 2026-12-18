# React Projects

[![CI](https://github.com/shobhitkmr1/React-Projects/actions/workflows/ci.yml/badge.svg)](https://github.com/shobhitkmr1/React-Projects/actions/workflows/ci.yml)
![React](https://img.shields.io/badge/React-18.2.0-61DAFB?logo=react&logoColor=000)
![Testing](https://img.shields.io/badge/Testing-Jest%20%2B%20RTL-C21325?logo=jest&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A structured collection of standalone React applications organized as isolated, independently buildable projects with automated CI validation and system design documentation.

---

## Project Index

| Project | Path | Stack | Status | Description |
| --- | --- | --- | --- | --- |
| **E-Signature** | [`E-Signature/signature`](E-Signature/signature) | React `18.2.0`, `react-scripts` `5.0.1`, Jest, React Testing Library | Starter Baseline (`v0.1.0`) | Client-side electronic signature workspace scaffolded with Create React App; see [System Design](docs/SYSTEM_DESIGN.md) for the current topology and target canvas architecture. |

---

## Repository Architecture

Each project under `React-Projects` maintains its own `package.json`, `package-lock.json`, `src/`, and `public/` directories so individual apps can evolve dependencies independently without cross-project version conflicts.

See **[docs/SYSTEM_DESIGN.md](docs/SYSTEM_DESIGN.md)** for full architectural diagrams, the E-Signature target design, testing/CI pipeline architecture, and scaling conventions.

```mermaid
flowchart TB
    Repo["React-Projects Repository"] --> Docs["docs/SYSTEM_DESIGN.md & Repo Standards"]
    Repo --> CI["GitHub Actions (.github/workflows/ci.yml)"]
    Repo --> Apps["Isolated Project Folders"]
    Apps --> ESig["E-Signature/signature (React 18 + CRA 5)"]
    ESig --> Entry["src/index.js (StrictMode + Web Vitals)"]
    ESig --> UI["src/App.js & src/App.css"]
    ESig --> Tests["src/App.test.js (Jest + Testing Library)"]
    CI -->|"npm ci, npm test, npm run build"| ESig
```

---

## Repository Structure

```text
React-Projects/
├── .github/
│   ├── workflows/
│   │   └── ci.yml                # Automated install, test, and production build checks
│   ├── ISSUE_TEMPLATE/           # Bug report and feature request templates
│   └── pull_request_template.md  # Pull request verification checklist
├── docs/
│   └── SYSTEM_DESIGN.md          # Multi-project structure & E-Signature system design
├── E-Signature/
│   └── signature/                # Isolated React application (CRA 5 + React 18)
│       ├── public/
│       ├── src/
│       └── package.json
├── .gitattributes
├── .gitignore
├── CONTRIBUTING.md               # Project onboarding and PR standards
├── LICENSE
└── README.md
```

---

## Getting Started

### Prerequisites

- **Node.js** `>= 20.x` (tested locally on Node `24.x`; CI validates on Node `20` and `22`)
- **npm** `>= 10.x`

### Running `E-Signature/signature`

```bash
git clone https://github.com/shobhitkmr1/React-Projects.git
cd React-Projects/E-Signature/signature
npm ci
npm start
```

Open `http://localhost:3000` in your browser.

### Testing & Production Build

```bash
# Run unit & component tests (non-interactive CI mode)
CI=true npm test

# Create optimized production bundle in build/
npm run build
```

---

## Contributing & License

Contributions and new React projects are welcome—please review [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.  
Licensed under the [MIT License](LICENSE).
