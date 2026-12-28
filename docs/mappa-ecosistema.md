# Mappa dell'ecosistema

**Italiano** · [English](en/ecosystem-map.md) · [Torna al README](../README.md)

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 220, "rankSpacing": 32, "nodeSpacing": 16, "padding": 8, "subGraphTitleMargin": {"top": 6, "bottom": 14}}, "themeVariables": {"fontSize": "18px"}}}%%
flowchart TB
  subgraph UI["1 · Desktop e Open WebUI"]
    direction LR
    WIN["OpenWebUI.exe<br/>C# · Dark · Tray"]
    OWUI["Open WebUI<br/>porta :3000"]
    WIN --> OWUI
  end

  subgraph LOC["2 · Locale · RTX 4060 8GB"]
    direction LR
    OLL["Ollama :11434<br/>FA=1 · KV q8_0"]
    QW["qwen3.5:9b<br/>8k GPU · 16k JS"]
    KB[("vdp-core RAG<br/>6 schede .md")]
    TUT["tutor-8k<br/>think: OFF"]
    OLL --> QW
    OLL --> TUT
    KB -.-> QW
  end

  subgraph CLD["3 · Cloud · OpenRouter"]
    direction LR
    OR["OpenRouter API<br/>ZDR · Cap $10/m"]
    GLM["z-ai/glm-5.4<br/>Modal · Web OFF"]
    PC["3 Preset Cloud<br/>TUTOR · GIT · IA"]
    OR --> GLM --> PC
  end

  subgraph SKL["4 · Gemini Skills e Script"]
    direction LR
    S1["IA LOCALE / VDP<br/>tuning & audit"]
    S2["assistente-git<br/>IT/EN & commit"]
    S3["BURP tutor<br/>lab & debrief"]
    PY["Script Python<br/>patch JSON"]
    S1 --> PY
  end

  OWUI --> OLL
  OWUI --> OR
  PY -.->|"import pulito"| OWUI
  S1 -.->|"audit & regole"| OR

  %% invisible links: stack the blocks vertically
  S2 ~~~ S3
  PC ~~~ KB
  PC ~~~ OLL
  PY ~~~ WIN
  S3 ~~~ WIN

  classDef ui fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#f0f9ff
  classDef loc fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#ecfdf5
  classDef rag fill:#451a03,stroke:#fbbf24,stroke-width:2px,color:#fffbeb
  classDef cld fill:#2e1065,stroke:#c084fc,stroke-width:2px,color:#faf5ff
  classDef skl fill:#164e63,stroke:#22d3ee,stroke-width:2px,color:#ecfeff

  class WIN,OWUI ui
  class OLL,QW,TUT loc
  class KB rag
  class OR,GLM,PC cld
  class S1,S2,S3,PY skl

  style UI fill:#0f172a,stroke:#38bdf8,stroke-dasharray:4 3,color:#7dd3fc
  style LOC fill:#022c22,stroke:#34d399,stroke-dasharray:4 3,color:#6ee7b7
  style CLD fill:#1e1033,stroke:#c084fc,stroke-dasharray:4 3,color:#d8b4fe
  style SKL fill:#082f49,stroke:#22d3ee,stroke-dasharray:4 3,color:#67e8f9
```

**Legenda colori:**
`Azzurro` Interfaccia ·
`Verde` GPU locale ·
`Ambra` RAG `vdp-core` ·
`Viola` Cloud OpenRouter ·
`Ciano` Skill e script
