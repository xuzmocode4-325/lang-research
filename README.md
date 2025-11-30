# Lang Research

A comprehensive research project exploring LangGraph, LangChain, and multi-agent AI systems for database column mapping, RAG (Retrieval-Augmented Generation), and intelligent agent workflows.

## Project Structure

```
lang-research/
├── project-research/          # Main research directory
│   ├── assets/                # Project assets and resources
│   ├── docs/                  # Documentation
│   ├── research/              # Research experiments and notebooks
│   │   ├── fandi/             # Fandi's research work
│   │   ├── katlego/           # Katlego's research work
│   │   │   ├── experiments/   # Experimental notebooks
│   │   │   │   ├── database_gen.ipynb       # Database generation and mapping
│   │   │   │   ├── database_rename.ipynb    # Database renaming utilities
│   │   │   │   ├── databse_targets.ipynb    # Target column management
│   │   │   │   └── column_rag/              # RAG for column mapping
│   │   │   ├── notes/         # Research notes and explorations
│   │   │   │   ├── graphs/    # LangGraph workflow examples
│   │   │   │   ├── memory/    # Memory management patterns
│   │   │   │   └── ux/        # User experience and streaming
│   │   │   └── studio/        # LangGraph Studio configurations
│   │   └── luthfi/            # Luthfi's research work
│   └── src/                   # Source code
│       └── tablogs_research/  # Main package
├── requirements.txt           # Python dependencies
└── README.md                  # This file
```

## Key Components

### Database Column Mapping
- `experiments/database_gen.ipynb`: SQLite database setup and column target management
- Uses the `UpsertTargets` class for idempotent upserting of target columns
- Supports both SQLite and PostgreSQL backends
- Implements foreign key relationships and constraints

### Column RAG System
- `experiments/column_rag/`: Retrieval-Augmented Generation for intelligent column mapping
- `custom_agent.ipynb`: Custom agent implementations
- `prebuilt_agent.ipynb`: Pre-built LangGraph agent workflows

### LangGraph Exploration
- `notes/graphs/`: Progressive examples from basic graphs to deployment
  - Basic graph setup
  - Tool-chain graph patterns
  - Router graph implementations
  - Agent graph architectures
  - Memory graph patterns
  - Graph deployment strategies

### Memory Management
- `notes/memory/`: Advanced memory patterns
  - Schema definitions
  - Reducer patterns
  - Multi-schema configurations
  - Memory trimming strategies
  - Summary-based memory
  - External memory integration

### Studio Integration
- `studio/`: LangGraph Studio configurations for agent visualization and testing
- Dynamic breakpoints and debugging
- Agent chatbot implementations

## Dependencies

The project uses a comprehensive stack of LLM and AI libraries:
- **LangChain**: Core LLM framework (`langchain`, `langchain-core`, `langchain-community`)
- **LangGraph**: Graph-based agent orchestration
- **LLM Providers**: OpenAI, Groq integrations
- **Data Processing**: Pandas, SQLAlchemy, SQLite, PostgreSQL support
- **Jupyter**: Interactive notebooks for research and experimentation

See `requirements.txt` for the complete dependency list.

## Getting Started

### Prerequisites
- Python 3.8+
- Conda or virtualenv for environment management

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd lang-research
```

2. Create and activate a conda environment:
```bash
conda create -n langgraph-env python=3.10
conda activate langgraph-env
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

### Running Experiments

1. Navigate to the experiments directory:
```bash
cd project-research/research/katlego/experiments
```

2. Start Jupyter:
```bash
jupyter notebook
```

3. Open any `.ipynb` file to explore the research

## Research Areas

### 1. Database Schema Mapping
Research into intelligent column mapping between different database schemas using LLMs and RAG.

### 2. Agent Workflows
Exploration of LangGraph's capabilities for building complex multi-step agent workflows with memory management.

### 3. Graph-Based Orchestration
Study of different graph patterns:
- Sequential workflows
- Conditional routing
- Tool integration
- Memory management
- Deployment patterns

### 4. Retrieval-Augmented Generation
Implementing RAG systems for context-aware column mapping and intelligent database schema understanding.

## Contributing

Each team member has their own research directory:
- **Fandi**: `research/fandi/`
- **Katlego**: `research/katlego/`
- **Luthfi**: `research/luthfi/`

## Notes

- Experiments are organized in Jupyter notebooks for interactive exploration
- Database work uses SQLite for local development and PostgreSQL for production
- All agent configurations are compatible with LangGraph Studio for visualization and debugging

## License

To be determined.
