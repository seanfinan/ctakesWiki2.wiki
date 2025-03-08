# Code Modules

Apache cTAKES has a collection of different code modules, each handling different aspects of clinical NLP.

```mermaid
flowchart LR
    Documents@{ shape: docs, label: "Document Files" }
    Documents -.-> Reader(Read Files)
    subgraph Default Clinical Pipeline
    direction TB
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
    SubjectTK -.-> NoWriter1("`__No Default Writer__`") 
    subgraph Default Relation Pipeline
    direction TB
    SubjectTK -- Other Piper --> DegreeOf[Find Severity]
    DegreeOf --> LocationOf[Find Location]
    end
    LocationOf -.-> NoWriter2("`__No Default Writer__`") 
    subgraph Default Relation Temporal Pipeline
    direction TB
    LocationOf -- Other Piper --> Events[Find Time Events]
    Events --> Timex[Find Times]
    Timex --> DTR["Find Event-Doc Time Relations"]
    DTR --> ETLinks["Find Event-Time Relations"]
    ETLinks --> EELinks["Find Event-Event Relations"]
    end
    EELinks -.-> NoWriter3("`__No Default Writer__`") 


```
