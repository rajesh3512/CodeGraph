# CodeGraph 🧠

### From Code Reading to Code Understanding.

**CodeGraph** is an AI-powered codebase intelligence platform designed to understand software repositories, map relationships between code components, explain dependencies, and help developers reason about the impact of code changes.

The goal is to move beyond traditional code search and build a system that understands how a software project works internally.

---

## 🎯 Vision

Understanding a large or unfamiliar codebase can be challenging.

Developers often need to investigate:

- Which files define a particular function?
- How are modules connected?
- Which functions call other functions?
- What components might be affected by a code change?
- How does a particular part of the application work?

CodeGraph aims to answer these questions by converting software repositories into structured, navigable knowledge graphs.

The long-term vision is to build a **verifiable AI software engineering assistant** that understands code before proposing changes and verifies those changes before application.

## ✨ Current Capabilities

The project is under active development.

| Feature | Description | Status |
|---|---|---|
| Repository cloning | Clone GitHub repositories for analysis | Implemented |
| File discovery | Discover source files within repositories | Implemented |
| Python parsing | Parse Python source using Tree-sitter | Implemented |
| Symbol extraction | Extract classes, functions and methods | Implemented |
| Import resolution | Resolve internal Python imports | Implemented |
| Graph generation | Generate repository and code relationship graphs | Implemented |
| Call extraction | Extract function and method calls | Implemented |
| Call resolution | Resolve call targets across Python modules | In progress |
| AI code explanations | Evidence-based explanations of code | Planned |
| Change impact analysis | Identify potentially affected components | Planned |
| Change verification | Verify proposed modifications before application | Planned |

## 🏗️ Architecture

CodeGraph consists of a frontend application and a backend code intelligence engine.

```text
                 CODEGRAPH
                     |
          +----------+----------+
          |                     |
       Frontend              Backend
          |                     |
       Next.js               FastAPI
       React                    |
       TypeScript          Repository Engine
       Tailwind                 |
          |              +------+------+
          |              |             |
          |         File Discovery  Git Cloning
          |              |
          |          Tree-sitter
          |              |
          |        Symbol Extraction
          |              |
          |        Import Resolution
          |              |
          |         Call Analysis
          |              |
          |         Graph Builder
          |              |
          +-------- Code Graph
```

## 🛠️ Technology Stack

### Frontend
- Next.js
- React
- TypeScript
- Tailwind CSS
- Supabase Auth

### Backend
- Python
- FastAPI
- Pydantic
- Uvicorn

### Code Intelligence
- Tree-sitter – Source-code parsing
- NetworkX – Graph-based relationship modelling
- GitPython – Repository operations

### Testing
- Pytest

## 🔍 How It Works

CodeGraph follows a structured repository analysis pipeline.

**1. Repository Ingestion**

A GitHub repository is cloned into a local workspace.

**2. File Discovery**

The system discovers supported source files for analysis.

**3. Source Code Parsing**

Tree-sitter parses Python source files and identifies code structures.

**4. Symbol Extraction**

The system extracts:
- Classes
- Functions
- Methods
- Imports
- Function calls

**5. Dependency Resolution**

Internal Python imports and function call relationships are resolved against indexed repository symbols.

**6. Graph Construction**

Repository entities and their relationships are represented as graph nodes and edges.

The graph can represent relationships such as:

- Repository → Files
- Files → Classes
- Files → Functions
- Classes → Methods
- Files → Imported Files
- Functions → Called Functions

## 🗺️ Development Roadmap

CodeGraph is being developed incrementally.

- [x] FastAPI backend foundation
- [x] Git repository cloning
- [x] Source file discovery
- [x] Tree-sitter Python parsing
- [x] Class and function extraction
- [x] Internal import resolution
- [x] Repository graph construction
- [x] Initial call graph implementation and regression tests
- [ ] Improve call graph accuracy and coverage
- [ ] Interactive dependency graph visualization
- [ ] Evidence-based AI code explanations
- [ ] Semantic code retrieval
- [ ] Change impact analysis
- [ ] Proposed code change generation
- [ ] Automated verification using isolated execution environments

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- Node.js
- npm
- Git

### 1. Clone the repository

```bash
git clone https://github.com/rajesh3512/CodeGraph.git

cd CodeGraph
```

### 2. Set up the backend

```powershell
cd backend

python -m venv venv

.\venv\Scripts\Activate.ps1

pip install -r requirements.txt
```

### 3. Start the backend

```powershell
uvicorn app.main:app --reload
```

The FastAPI server should be available at:

`http://127.0.0.1:8000`

API documentation:

`http://127.0.0.1:8000/docs`

### 4. Set up the frontend

Open another terminal:

```powershell
cd frontend

npm install

npm run dev
```

The frontend should be available at:

`http://localhost:3000`

*Note: Authentication and environment-dependent features may require local environment configuration.*

## 🧪 Running Tests

From the backend directory:

```powershell
pytest
```

## 🔐 Environment Configuration

Keep credentials and environment-specific configuration outside version control.

Use local `.env` files where required and provide placeholder environment variable names in documentation rather than committing secrets.

## 🔮 Long-Term Direction

The ultimate goal of CodeGraph is to support a verifiable software engineering workflow:

```text
UNDERSTAND
    ↓
EXPLAIN
    ↓
PROPOSE
    ↓
VERIFY
    ↓
APPROVE
    ↓
APPLY
```

Instead of blindly generating code, CodeGraph aims to understand the existing repository, provide evidence for its reasoning, evaluate proposed changes, and let developers retain control over application.

## 🤝 Contributions

CodeGraph is an evolving project.

Suggestions, discussions, bug reports, and contributions are welcome.

If you're interested in code intelligence, program analysis, graph-based systems, or AI-assisted software engineering, feel free to explore the repository.

## 👨‍💻 Author

**Rajesh**

GitHub: [@rajesh3512](https://github.com/rajesh3512)

---

⭐ If you find this project interesting, consider starring the repository.

**CodeGraph — Making Software Repositories Understandable.**
