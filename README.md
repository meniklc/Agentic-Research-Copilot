# Agentic-Research-Copilot

```mermaid
graph TD
    A[Research Papers .pdf] --> B[PyPDF Text Extraction]
    B --> C[Text Chunking: 500-word tokens]
    C --> D[Sentence Transformers: all-MiniLM-L6-v2]
    D --> E[(ChromaDB Vector Store)]
    
    F[User Query] --> G[Semantic Similarity Search]
    E --> G
    G --> H[CrewAI Multi-Agent Orchestration Engine]
    
    H --> I[Research Summary Agent]
    H --> J[Research Gap Finder Agent]
    H --> K[Idea Generator Agent]
    
    I --> L[Report Generator Agent]
    J --> L
    K --> L
    
    L --> M[Final Structured Research Report]

    %% Forced High-Contrast Dark Mode Styling %%
    style H fill:#4A154B,stroke:#E01E5A,stroke-width:2px,color:#fff
    style E fill:#1D2A44,stroke:#3A60A8,stroke-width:2px,color:#fff
    style M fill:#1E4620,stroke:#388E3C,stroke-width:2px,color:#fff
    
    %% Adjusting generic nodes for clean dark background borders %%
    classDef default fill:#1A1A1A,stroke:#555,stroke-width:1px,color:#fff;
