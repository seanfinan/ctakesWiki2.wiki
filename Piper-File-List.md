# Note

- Several piper files are included in cTAKES that are capable of running typical pipelines, including the [Default Clinical Pipeline](Default-Clinical-Pipeline).  
- Create your own [piper files](Piper-Files) to build custom pipelines.  
- Run piper files using a [GUI](Piper-File-Submitter), from the command line(Shell-Scripts#runpiperfilesh), or [programmatically](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/pipeline/PipelineBuilder.java).

[Basic Pipelines](#Basic-Pipelines)  
[Partial Pipelines](#Partial-Pipelines)  
[Pipelines with Sectionizer](#Pipelines-with-Sectionizer)  

---  
[Thread-Safe Basic Pipelines](#Thread-Safe-Basic-Pipelines)  
[Thread-Safe Partial Pipelines](#Thread-Safe-Partial-Pipelines)  
[Thread-Safe Pipelines with Sectionizer](#Thread-Safe-Pipelines-with-Sectionizer)  

---
## Basic Pipelines

Piper files containing pipelines that do not detect Sections or Lists.  
| Name | Description |
|---|---|
|[Default Clinical Pipeline](Default-Clinical-Pipeline)| Simplest pipeline packaged with cTAKES, with entities, and simple entity attributes such as normalized codes and negation.
|[Default Advanced Pipeline](ctakes-coreference#Default-Advanced-Pipeline)| Pipeline with degree-of and location-of relations, events, times, temporal relations, document creation time relations and coreferences.|
|[Default Coref Pipeline](ctakes-coreference#Default-Coref-Pipeline)| Pipeline with  coreference resolution.|
|[Default Fast Pipeline](ctakes-clinical-pipeline#Default-Fast-Pipeline)| Commands and parameters to create a plaintext document processing pipeline with UMLS entity lookup.|
|[Default Relation Coref Pipeline](ctakes-coreference#Default-Relation-Coref-Pipeline)| Pipeline with degree-of and location-of relations and coreference resolution.|
|[Default Relation Pipeline](ctakes-relation-extractor#Default-Relation-Pipeline)| Clinical Pipeline with degree-of and location-of relations.|
|[Default Relation Temporal Pipeline](ctakes-temporal#Default-Relation-Temporal-Pipeline)| Clinical Pipeline with degree-of, location-of, events, times, temporal and event-doc creation time relations.|
|[Default Temporal Coref Pipeline](ctakes-coreference#Default-Temporal-Coref-Pipeline)| Pipeline with events, times, temporal relations, document creation time relations and coreferences.|
|[Default Temporal Pipeline](ctakes-temporal#Default-Temporal-Pipeline)| Clinical Pipeline with events, times, event-event and event-time relations plus event-document creation time relations.|
|[Default Tokenizer Pipeline](ctakes-core#Default-Tokenizer-Pipeline)| Commands and parameters for a small tokenization pipeline.|
|[Full Tokenizer Pipeline](ctakes-core#Full-Tokenizer-Pipeline)| Commands and parameters for a small tokenization pipeline with sections, paragraphs and lists.|
|[Pbj Starter](ctakes-pbj#Pbj-Starter)|  This is a piper file that will perform initial steps required for running a ctakes-pbj pipeline.|
|[Pbj Stopper](ctakes-pbj#Pbj-Stopper)|  This is a piper file that will perform final steps required for stopping a ctakes-pbj pipeline.|
|[Cnlpt Negation](ctakes-examples-ctakes_cnlpt_py#Cnlpt-Negation)|This is an example piper file that will spin up a complete pbj pipeline.|

## Partial Pipelines

Piper files containing partial pipelines that cannot run alone, but are intended to be included in full pipelines using the piper `load` command.  
| Name | Description |
|---|---|
|[Assertion Sub Pipe](ctakes-assertion#Assertion-Sub-Pipe)| Commands and parameters to create a default entity attributes processing sub-pipeline.|
|[Attribute Cleartk Sub Pipe](ctakes-assertion#Attribute-Cleartk-Sub-Pipe)| Commands and parameters to create a default entity attributes processing sub-pipeline.|
|[Chunker Sub Pipe](ctakes-chunker#Chunker-Sub-Pipe)| Commands and parameters to create a default chunker processing sub-pipeline.|
|[Coref Sub Pipe](ctakes-coreference#Coref-Sub-Pipe)| Commands and parameters to create a default coreference processing sub-pipeline.|
|[Dictionary Sub Pipe](ctakes-dictionary-lookup-fast#Dictionary-Sub-Pipe)|  Commands and parameters to create a dictionary lookup sub-pipeline.|
|[Ne Contexts Sub Pipe](ctakes-ne-contexts#Ne-Contexts-Sub-Pipe)| Partial pipeline to add assertion (e.g. negation, uncertainty) attributes based upon context.|
|[Relation Sub Pipe](ctakes-relation-extractor#Relation-Sub-Pipe)| Commands and parameters to create a default relation extraction sub-pipeline.|
|[Temporal Sub Pipe](ctakes-temporal#Temporal-Sub-Pipe)| Commands and parameters to create a temporal processing sub-pipeline.|
|[Windowed Attribute Cleartk Sub Pipe](ctakes-assertion#Windowed-Attribute-Cleartk-Sub-Pipe)| Commands and parameters to create a default entity attributes processing sub-pipeline for large files.  This is not a full pipeline.|

## Pipelines with Sectionizer

Piper files containing pipelines that detect Sections and Lists.  
| Name | Description |
|---|---|
|[Sectioned Advanced Pipeline](ctakes-coreference#Sectioned-Advanced-Pipeline)| Pipeline with section, paragraph and list detection, degree-of and location-of relations ...|
|[Sectioned Coref Pipeline](ctakes-coreference#Sectioned-Coref-Pipeline)| Pipeline with section, paragraph and list detection and coreference resolution.|
|[Sectioned Fast Pipeline](ctakes-clinical-pipeline#Sectioned-Fast-Pipeline)| Commands and parameters to create a plaintext document processing pipeline with Sections, paragraphs and lists.|
|[Sectioned Relation Coref Pipeline](ctakes-coreference#Sectioned-Relation-Coref-Pipeline)| Pipeline with section, paragraph and list detection, degree-of and location-of relations and coreferences.|
|[Sectioned Relation Pipeline](ctakes-relation-extractor#Sectioned-Relation-Pipeline)| Clinical Pipeline with section, paragraph and list detection and degree-of and location-of relations|
|[Sectioned Relation Temporal Pipeline](ctakes-temporal#Sectioned-Relation-Temporal-Pipeline)| Clinical Pipeline with sections, paragraphs, lists, degree-of, location-of, events, times, temporal and event-doc creation time relations.|
|[Sectioned Temporal Coref Pipeline](ctakes-coreference#Sectioned-Temporal-Coref-Pipeline)| Pipeline with section, paragraph and list detection, events, times, temporal relations and document creation time relations.|
|[Sectioned Temporal Pipeline](ctakes-temporal#Sectioned-Temporal-Pipeline)| Clinical Pipeline with sections, paragraphs, lists, events, times, temporal and event-doc creation time relations.|

## Thread-Safe Basic Pipelines

Piper files containing pipelines that do not detect Sections or Lists.  Thread-Safe Annotation Engines and Writers are used in these pipelines.  
| Name | Description |
|---|---|
|[Ts Default Advanced Pipeline](ctakes-coreference#Ts-Default-Advanced-Pipeline)| Thread-safe Pipeline with degree-of and location-of relations, events, times, temporal relations, document creation time relations and coreferences.|
|[Ts Default Coref Pipeline](ctakes-coreference#Ts-Default-Coref-Pipeline)| Thread-safe Pipeline with  coreference resolution.|
|[Ts Default Fast Pipeline](ctakes-clinical-pipeline#Ts-Default-Fast-Pipeline)| Commands and parameters to create a thread-safe plaintext document processing pipeline with UMLS lookup.|
|[Ts Default Relation Coref Pipeline](ctakes-coreference#Ts-Default-Relation-Coref-Pipeline)| Thread-safe Pipeline with degree-of and location-of relations and coreference resolution.|
|[Ts Default Relation Pipeline](ctakes-relation-extractor#Ts-Default-Relation-Pipeline)| Thread Safe Default Clinical Pipeline with degree-of and location-of relations|
|[Ts Default Relation Temporal Pipeline](ctakes-temporal#Ts-Default-Relation-Temporal-Pipeline)| Thread Safe Clinical Pipeline with degree-of and location-of relations, events, times, temporal abd event-doc creation time relations.|
|[Ts Default Temporal Coref Pipeline](ctakes-coreference#Ts-Default-Temporal-Coref-Pipeline)| Thread-safe Pipeline with events, times, temporal relations, document creation time relations and coreferences.|
|[Ts Default Temporal Pipeline](ctakes-temporal#Ts-Default-Temporal-Pipeline)| Thread Safe Default Clinical Pipeline with events, times, event-event and event-time relations plus event-document creation time relations|
|[Ts Default Tokenizer Pipeline](ctakes-core#Ts-Default-Tokenizer-Pipeline)| Commands and parameters for a small thread-safe tokenization pipeline.|
|[Ts Full Tokenizer Pipeline](ctakes-core#Ts-Full-Tokenizer-Pipeline)| Commands and parameters for a small thread-safe tokenization pipeline with sections, paragraphs and lists.|

## Thread-Safe Partial Pipelines

Piper files containing partial pipelines that cannot run alone, but are intended to be included in full pipelines using the piper `load` command.  Thread-Safe Annotation Engines and Writers are used in these partial pipelines.  
| Name | Description |
|---|---|
|[Ts Attribute Cleartk Sub Pipe](ctakes-assertion#Ts-Attribute-Cleartk-Sub-Pipe)| Commands and parameters to create a thread-safe default entity attributes processing sub-pipeline.|
|[Ts Chunker Sub Pipe](ctakes-chunker#Ts-Chunker-Sub-Pipe)| Commands and parameters to create a thread-safe default chunker processing sub-pipeline.|
|[Ts Coref Sub Pipe](ctakes-coreference#Ts-Coref-Sub-Pipe)| Commands and parameters to create a thread-safe default coreference processing sub-pipeline.|
|[Ts Dictionary Sub Pipe](ctakes-dictionary-lookup-fast#Ts-Dictionary-Sub-Pipe)|  Commands and parameters to create a default dictionary lookup sub-pipeline.|
|[Ts Relation Sub Pipe](ctakes-relation-extractor#Ts-Relation-Sub-Pipe)| Commands and parameters to create a relation extraction sub-pipeline.|
|[Ts Temporal Sub Pipe](ctakes-temporal#Ts-Temporal-Sub-Pipe)| Commands and parameters to create a thread safe temporal processing sub-pipeline.|

## Thread-Safe Pipelines with Sectionizer

Piper files containing pipelines that detect Sections and Lists.  Thread-Safe Annotation Engines and Writers are used in these pipelines.  
| Name | Description |
|---|---|
|[Ts Sectioned Advanced Pipeline](ctakes-coreference#Ts-Sectioned-Advanced-Pipeline)| Thread-safe Pipeline with section, paragraph and list detection, degree-of and location-of relations ...|
|[Ts Sectioned Coref Pipeline](ctakes-coreference#Ts-Sectioned-Coref-Pipeline)| Thread-safe Pipeline with section, paragraph and list detection and coreference resolution.|
|[Ts Sectioned Fast Pipeline](ctakes-clinical-pipeline#Ts-Sectioned-Fast-Pipeline)| Commands and parameters to create a thread-safe plaintext document processing pipeline with Sections, paragraphs and lists.|
|[Ts Sectioned Relation Coref Pipeline](ctakes-coreference#Ts-Sectioned-Relation-Coref-Pipeline)| Thread-safe Pipeline with section, paragraph and list detection, degree-of and location-of relations and coreferences.|
|[Ts Sectioned Relation Pipeline](ctakes-relation-extractor#Ts-Sectioned-Relation-Pipeline)| Thread Safe Clinical Pipeline with section, paragraph and list detection and degree-of and location-of relations.|
|[Ts Sectioned Relation Temporal Pipeline](ctakes-temporal#Ts-Sectioned-Relation-Temporal-Pipeline)| Thread safe Clinical Pipeline with sections, paragraphs, lists, degree-of, location-of, events, times, temporal and event-doc creation time relations.|
|[Ts Sectioned Temporal Coref Pipeline](ctakes-coreference#Ts-Sectioned-Temporal-Coref-Pipeline)| Thread-safe Pipeline with section, paragraph and list detection, events, times, temporal relations and document creation time relations.|
|[Ts Sectioned Temporal Pipeline](ctakes-temporal#Ts-Sectioned-Temporal-Pipeline)| Thread safe Clinical Pipeline with sections, paragraphs, lists, events, times, temporal and event-doc creation time relations.|

