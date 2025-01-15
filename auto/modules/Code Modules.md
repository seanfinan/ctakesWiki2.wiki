# Code Modules

Apache cTAKES has a collection of different code modules, each handling different aspects of clinical NLP.

```mermaid
flowchart TD
    A{type-system} --> B(utils)
    B --> C[core]
    C -->|Pipeline| D{clinical-pipeline}
    C --> E[dictionary-lookup-fast]
    C -->|Three| F[fa:fa-car Car]
```
