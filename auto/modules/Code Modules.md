# Code Modules

Apache cTAKES has a collection of different code modules, each handling different aspects of clinical NLP.

```mermaid
flowchart TB
    NoWriter1@{ shape: lean-r, label: "`__No Default Writer__`" }
    NoWriter2@{ shape: lean-r, label: "`__No Default Writer__`" }
    NoWriter3@{ shape: lean-r, label: "`__No Default Writer__`" }
    NoWriter4@{ shape: lean-r, label: "`__No Default Writer__`" }
    classDef DashBorder color: #FF0000, fill: #FFE2E2, stroke-dasharray: 5 5;
    class NoWriter1 DashBorder;
    class NoWriter2 DashBorder;
    class NoWriter3 DashBorder;
    class NoWriter4 DashBorder;
    Documents@{ shape: docs, label: "Document Files" }
    %%      DEFAULT CLINICAL PIPELINE
    subgraph DEFAULT["`**Default Clinical Pipeline**`"]
    %% direction TB
    Reader(Read Files)
    Reader --> SentDetecter[Find Sentences]
    SentDetecter --> Tokenizers[Find Tokens]
    Tokenizers --> POSTagger[Assign Parts of Speech]
    POSTagger --> Chunker[Find Chunks]
    Chunker --> NER[Find and Normalize Entities]
    NER --> PolarityTK[Assign Negation]
    PolarityTK --> UncertaintyTK[Assign Uncertainty]
    UncertaintyTK --> HistoryTK[Assign History]
    HistoryTK --> ConditionTK[Assign Conditional]
    ConditionTK --> GenericTK[Assign Generic]
    GenericTK --> SubjectTK[Assign Subject]
    end
    SubjectTK -.-> NoWriter1
    %%      RELATIONS
    subgraph RELATIONS ["`**Relation sub-Pipeline**`"]
    %% direction TB
    DegreeOf[Find Severity]
    DegreeOf --> LocationOf[Find Location]
    end
    LocationOf -.-> NoWriter2
    %%      TEMPORAL 
    subgraph TEMPORAL ["`**Temporal sub-Pipeline**`"]
    %% direction TB
    Events[Find Time Events]
    Events --> Timex[Find Times]
    Timex --> DTR["Find Event-Doc Time Relations"]
    DTR --> ETLinks["Find Event-Time Relations"]
    ETLinks --> EELinks["Find Event-Event Relations"]
    end
    EELinks -.-> NoWriter3
    %%      COREF
    subgraph COREF ["`**Coreferences sub-Pipeline**`"]
    %% direction TB
    Corefs[Find Coreferences]
    end
    Corefs -.-> NoWriter4
    %%     TIE IT ALL TOGETHER
    Documents -.-> DEFAULT
    RelationsQ{Relations?}
    TemporalQ{Temporal?}
    CorefQ{Coreferences?}
    Stop@{ shape: dbl-circ, label: "Stop" }
    SubjectTK --> RelationsQ
    LocationOf --> TemporalQ
    EELinks --> CorefQ
    RelationsQ -- Yes --> RELATIONS
    RelationsQ -- No --> TemporalQ
    TemporalQ -- Yes --> TEMPORAL
    TemporalQ -- No --> CorefQ
    CorefQ -- Yes --> COREF
    CorefQ -- No --> Stop
```
