Several [piper files](Piper-Files) are included in cTAKES that are capable of running typical pipelines, 
including the [Default Clinical Pipeline](Introduction-to-Pipelines#Default-Clinical-Pipeline).  
[Create your own piper file](Writing-Your-Piper-File) to extend these pipelines or build custom pipelines.  
There is a [flow diagram](Pipeline-Diagrams) of the basic pipelines that may also be helpful.
<br/>
The listed piper files are divided amongst the [cTAKES Modules](Code+Modules) based upon relevancy.
They also all have the filename extension ".piper".
When running piper files included with cTAKES, specifying the module/directory and the .piper extension is not normally required.  
<br/>
Run pipelines defined in piper files using the [Piper File Submitter GUI](Piper-File-Submitter), 
the [PiperFileRunner](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/pipeline/PiperFileRunner.java) Java class,
or on a command line with the [runPiperFile](Shell-Scripts#runPiperFile.sh) script _(Binary Build Only)_.  

### Pipeline Types
[Basic](#Basic-Pipelines)  
[Partial](#Partial-Pipelines)  
[Basic With a Sectionizer](#Pipelines-with-a-Sectionizer)  

---
## Basic Pipelines

Basic pipelines do not detect or normalize Sections or Lists and their [piper files](Piper-Files).  

|                                   Name / Type                                   | Piper File                                                                                                                                                                                      | Description   |
|:-------------------------------------------------------------------------------:|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
|   **[Default Clinical](ctakes-clinical-pipeline#Default-Clinical-Pipeline)**    | [`DefaultFastPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-clinical-pipeline/src/user/resources/org/apache/ctakes/clinical/pipeline/DefaultFastPipeline.piper)                   | A plaintext document processing pipeline with UMLS entity lookup and entity assertion attributes. |
|                                                                                 |                                                                                                                                                                                                 |   |
|     [Default Relation](ctakes-relation-extractor#Default-Relation-Pipeline)     | [`DefaultRelationPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/user/resources/org/apache/ctakes/relation/extractor/pipeline/DefaultRelationPipeline.piper) | Default Clinical Pipeline with degree-of and location-of relations.   |
|          [Default Temporal](ctakes-temporal#Default-Temporal-Pipeline)          | [`DefaultTemporalPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/user/resources/org/apache/ctakes/temporal/pipeline/DefaultTemporalPipeline.piper)                    | Default Clinical Pipeline with events, times, event-event and event-time relations plus event-document creation time relations.   |
|           [Default Coref](ctakes-coreference#Default-Coref-Pipeline)            | [`DefaultCorefPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/DefaultCorefPipeline.piper)                    | Default Clinical Pipeline with  coreference resolution.   |
|                                                                                 |                                                                                                                                                                                                 |   |
| [Default Relation Temporal](ctakes-temporal#Default-Relation-Temporal-Pipeline) | [`DefaultRelationTemporalPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/user/resources/org/apache/ctakes/temporal/pipeline/DefaultRelationTemporalPipeline.piper)    | Default Clinical Pipeline with degree-of, location-of, events, times, temporal and event-doc creation time relations. |
|  [Default Relation Coref](ctakes-coreference#Default-Relation-Coref-Pipeline)   | [`DefaultRelationCorefPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/DefaultRelationCorefPipeline.piper)    | Default Clinical  Pipeline with degree-of and location-of relations and coreference resolution.   |
|  [Default Temporal Coref](ctakes-coreference#Default-Temporal-Coref-Pipeline)   | [`DefaultTemporalCorefPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/DefaultTemporalCorefPipeline.piper)    | Default Clinical Pipeline with events, times, temporal relations, document creation time relations and coreferences.  |
|          [Default Full](ctakes-coreference#Default-Advanced-Pipeline)           | [`DefaultAdvancedPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/DefaultAdvancedPipeline.piper)              | Default Clinical Pipeline with degree-of and location-of relations, events, times, temporal relations, document creation time relations and coreferences. |
|                                                                                 |                                                                                                                                                                                                 |   |
|           [Default Tokenizer](ctakes-core#Default-Tokenizer-Pipeline)           | [`DefaultTokenizerPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-core/src/user/resources/org/apache/ctakes/core/pipeline/DefaultTokenizerPipeline.piper)                          | A small tokenization pipeline.|
|                                                                                 |                                                                                                                                                                                                 |   |
|        [Cnlpt Negation](ctakes-examples-ctakes_cnlpt_py#Cnlpt-Negation)         | [`CnlptNegation`](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/user/resources/org/apache/ctakes/examples/ctakes_cnlpt_py/pipeline/CnlptNegation.piper) | Example piper file that spins up a complete pbj pipeline. |

## Partial Pipelines

Piper files containing partial pipelines that cannot run alone, but are intended to be included in full pipelines using the piper `load` command.  

|                                         Name / Type                                         | Piper File                                                                                                                                                                   |Description|
|:-------------------------------------------------------------------------------------------:|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---|
|          [Dictionary Sub-pipe](ctakes-dictionary-lookup-fast#Dictionary-Sub-Pipe)           | [`DictionarySubPipe`](https://github.com/apache/ctakes/blob/main/ctakes-dictionary-lookup-fast/src/user/resources/org/apache/ctakes/dictionary/lookup/fast/pipeline/DictionarySubPipe.piper) | A dictionary lookup sub-pipeline.|
|                                                                                             |                                                                                                                                                                              ||
|                  [Assertion Sub-pipe](ctakes-assertion#Assertion-Sub-Pipe)                  | [`AssertionSubPipe`](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/user/resources/org/apache/ctakes/assertion/pipeline/AssertionSubPipe.piper) | A default entity attributes processing sub-pipeline.|
|          [Attribute Cleartk Sub-pipe](ctakes-assertion#Attribute-Cleartk-Sub-Pipe)          | [`AttributeCleartkSubPipe`](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/user/resources/org/apache/ctakes/assertion/pipeline/AttributeCleartkSubPipe.piper) | A default entity attributes processing sub-pipeline.|
| [Windowed Attribute Cleartk Sub-pipe](ctakes-assertion#Windowed-Attribute-Cleartk-Sub-Pipe) | [`WindowedAttributeCleartkSubPipe`](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/user/resources/org/apache/ctakes/assertion/WindowedAttributeCleartkSubPipe.piper) | A default entity attributes processing sub-pipeline for large files.  This is not a full pipeline.|
|               [Ne Contexts Sub-pipe](ctakes-ne-contexts#Ne-Contexts-Sub-Pipe)               | [`NeContextsSubPipe`](https://github.com/apache/ctakes/blob/main/ctakes-ne-contexts/src/user/resources/org/apache/ctakes/ne/contexts/pipeline/NeContextsSubPipe.piper) | Partial pipeline to add assertion (e.g. negation, uncertainty) attributes based upon context.|
|                                                                                             |                                                                                                                                                                              ||
|                     [Chunker Sub-pipe](ctakes-chunker#Chunker-Sub-Pipe)                     | [`ChunkerSubPipe`](https://github.com/apache/ctakes/blob/main/ctakes-chunker/src/user/resources/org/apache/ctakes/chunker/pipeline/ChunkerSubPipe.piper)  | A default chunker processing sub-pipeline.|
|                                                                                             |                                                                                                                                                                              ||
|              [Relation Sub-pipe](ctakes-relation-extractor#Relation-Sub-Pipe)               | [`RelationSuPipe`](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/user/resources/org/apache/ctakes/relation/extractor/pipeline/RelationSubPipe.piper) | A default relation extraction sub-pipeline.|
|                                                                                             |                                                                                                                                                                              ||
|                   [Temporal Sub-pipe](ctakes-temporal#Temporal-Sub-Pipe)                    | [`TemporalSubPipe`](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/user/resources/org/apache/ctakes/temporal/pipeline/TemporalSubPipe.piper) | A temporal processing sub-pipeline.|
|                                                                                             |                                                                                                                                                                              ||
|                     [Coref Sub-pipe](ctakes-coreference#Coref-Sub-Pipe)                     | [`CorefSubPipe`](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/CorefSubPipe.piper) | A default coreference processing sub-pipeline.|
|                                                                                             |                                                                                                                                                                              ||
|                            [Pbj Starter](ctakes-pbj#Pbj-Starter)                            | [`PbjStarter`](https://github.com/apache/ctakes/blob/main/ctakes-pbj/src/user/resources/org/apache/ctakes/pbj/pipeline/PbjStarter.piper)   | Performs initial steps required for running a ctakes-pbj pipeline. |
|                            [Pbj Stopper](ctakes-pbj#Pbj-Stopper)                            | [`PbjStopper`](https://github.com/apache/ctakes/blob/main/ctakes-pbj/src/user/resources/org/apache/ctakes/pbj/pipeline/PbjStopper.piper)    | Performs final steps required for stopping a ctakes-pbj pipeline. |

## Pipelines with a Sectionizer

Piper files containing pipelines that detect Sections and Lists.  

|                                     Name / Type                                      | Piper File                                                                                                                                                                         | Description   |
|:------------------------------------------------------------------------------------:|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| **[Sectionizing Clinical](ctakes-clinical-pipeline#Sectionizing-Clinical-Pipeline)** | [`SectionedFastPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-clinical-pipeline/src/user/resources/org/apache/ctakes/clinical/pipeline/SectionedFastPipeline.piper)  | A plaintext document processing pipeline with Sections, paragraphs and lists, UMLS entity lookup and entity assertion attributes. |
|                                                                                      |                                                                                                                                                                                    |   |
|     [Sectioned Relation](ctakes-relation-extractor#Sectioned-Relation-Pipeline)      | [`SectionedRelationPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/user/resources/org/apache/ctakes/relation/extractor/pipeline/SectionedRelationPipeline.piper) | Sectionizing Clinical Pipeline with degree-of and location-of relations   |
|          [Sectioned Temporal](ctakes-temporal#Sectioned-Temporal-Pipeline)           | [`SectionedTemporalPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/user/resources/org/apache/ctakes/temporal/pipeline/SectionedTemporalPipeline.piper)   | Sectionizing Clinical Pipeline with events, times, temporal and event-doc creation time relations.|
|            [Sectioned Coref](ctakes-coreference#Sectioned-Coref-Pipeline)            | [`SectionedCorefPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/SectionedCorefPipeline.piper)   |  Sectionizing Clinical Pipeline with coreference resolution.  |
|                                                                                      |                                                                                                                                                                                    |   |
| [Sectioned Relation Temporal](ctakes-temporal#Sectioned-Relation-Temporal-Pipeline)  | [`DefaultRelationTemporalPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/user/resources/org/apache/ctakes/temporal/pipeline/DefaultRelationTemporalPipeline.piper) | Sectionizing Clinical Pipeline with degree-of, location-of, events, times, temporal and event-doc creation time relations.|
|   [Sectioned Relation Coref](ctakes-coreference#Sectioned-Relation-Coref-Pipeline)   | [`SectionedRelationCorefPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/SectionedRelationCorefPipeline.piper) | Sectionizing Clinical Pipeline with degree-of and location-of relations and coreferences. |
|   [Sectioned Temporal Coref](ctakes-coreference#Sectioned-Temporal-Coref-Pipeline)   | [`SectionedTemporalCorefPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/SectionedTemporalCorefPipeline.piper) | Sectionizing Clinical Pipeline with events, times, temporal relations and document creation time relations.   |
|           [Sectioned Full](ctakes-coreference#Sectioned-Advanced-Pipeline)           | [`SectionedAdvancedPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/SectionedAdvancedPipeline.piper) | Sectionizing Clinical Pipeline with degree-of and location-of relations ...   |
|                                                                                      |                                                                                                                                                                                    |   |
|              [Sectioned Tokenizer](ctakes-core#Full-Tokenizer-Pipeline)              | [`FullTokenizerPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-core/src/user/resources/org/apache/ctakes/core/pipeline/FullTokenizerPipeline.piper)                   | A small tokenization pipeline with sections, paragraphs and lists.|


---
## Thread-safe Pipelines

There are equivalent versions of several included pipelines that can be run in concurrent threads.  
Running these pipelines on a powerful machine with multiple processors may be faster than running a single-threaded pipeline, 
but in tests the speed has not increased with the number of threads in a linear fashion. 
In other words, running with two threads is not twice the speed of running with a single thread. 
The multi-threading capability of cTAKES is added for simplification, not optimization.  
Many techniques have been used to run documents through cTAKES more quickly.  
Some have used REST services, 
external frameworks such as [Apache Spark](https://spark.apache.org/) and [Apache BEAM](https://beam.apache.org/), 
and cTAKES-PBJ.  
There are a few [Videos](https://github.com/apache/ctakes/wiki/Videos) in this wiki covering some high-performance configurations of cTAKES.  
You can also find papers on the subject, 
such as "[Experiences implementing scalable, containerized, cloud-based NLP for extracting biobank participant phenotypes at scale](https://pmc.ncbi.nlm.nih.gov/articles/PMC7382623/)".  
Depending upon your circumstances, 
the easiest thing to do may be to split your corpus into different directories and run each directory in its own instance of cTAKES.

**NOTE:** You can find external unofficial code repositories that uses cTAKES, but they should be used with care.
The Apache cTAKES team will not provide any support for them, they are frequently out of date,
some contain erroneous information, and (in my opinion) many do not utilize the best aspects of cTAKES. 
They sometimes smell like the _copy-paste_ "how-to, "ranked list", and other web pages that are woefully prolific on the web.  
If you author code related to cTAKES in which you have confidence and believe would be useful to others, 
please contact the cTAKES team.  It may be much more beneficial to the public to have your code in cTAKES itself, 
rather than in its own repository. 
You will be credited with any contribution, 
and you may even be offered a chance to join the cTAKES development team and/or the management committee. 
In addition, the cTAKES team can assist with future changes and enhancements.  

[Thread-Safe Basic](#Thread-Safe-Basic-Pipelines)  
[Thread-Safe Partial](#Thread-Safe-Partial-Pipelines)  
[Thread-Safe with a Sectionizer](#Thread-Safe-Pipelines-with-a-Sectionizer)

## Thread-Safe Basic Pipelines

Piper files containing pipelines that do not detect Sections or Lists. Thread-Safe Annotation Engines and Writers are used in these pipelines.  

|                                      Name / Type                                       | Piper File   | Description   |
|:--------------------------------------------------------------------------------------:|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
|       [Thread-Safe Clinical](ctakes-clinical-pipeline#Ts-Default-Fast-Pipeline)        | [`TsDefaultFastPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-clinical-pipeline/src/user/resources/org/apache/ctakes/clinical/pipeline/TsDefaultFastPipeline.piper)| A thread-safe plaintext document processing pipeline with UMLS lookup and entity assertion attributes.  |
|                                                                                        |  |   |
|     [Thread-Safe Relation](ctakes-relation-extractor#Ts-Default-Relation-Pipeline)     | [`TsDefaultRelationPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/user/resources/org/apache/ctakes/relation/extractor/pipeline/TsDefaultRelationPipeline.piper) | Thread-safe Clinical Pipeline with degree-of and location-of relations|
|          [Thread-Safe Temporal](ctakes-temporal#Ts-Default-Temporal-Pipeline)          | [`TsDefaultTemporalPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/user/resources/org/apache/ctakes/temporal/pipeline/TsDefaultTemporalPipeline.piper) | Thread-safe Clinical Pipeline with events, times, event-event and event-time relations plus event-document creation time relations|
|           [Thread-Safe Coref](ctakes-coreference#Ts-Default-Coref-Pipeline)            | [`TsDefaultCorefPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/TsDefaultCorefPipeline.piper) | TThread-safe Clinical Pipeline with  coreference resolution.  |
|                                                                                        |  |   |
| [Thread-Safe Relation Temporal](ctakes-temporal#Ts-Default-Relation-Temporal-Pipeline) | [`TsDefaultRelationTemporalPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/user/resources/org/apache/ctakes/temporal/pipeline/TsDefaultRelationTemporalPipeline.piper) | Thread-safe Clinical Pipeline with degree-of and location-of relations, events, times, temporal abd event-doc creation time relations.|
|  [Thread-Safe Relation Coref](ctakes-coreference#Ts-Default-Relation-Coref-Pipeline)   | [`TsDefaultRelationCorefPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/TsDefaultRelationCorefPipeline.piper) | Thread-safe Clinical Pipeline with degree-of and location-of relations and coreference resolution.|
|  [Thread-Safe Temporal Coref](ctakes-coreference#Ts-Default-Temporal-Coref-Pipeline)   | [`TsDefaultTemporalCorefPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/TsDefaultTemporalCorefPipeline.piper) | Thread-safe Clinical Pipeline with events, times, temporal relations, document creation time relations and coreferences.  |
|          [Thread-Safe Full](ctakes-coreference#Ts-Default-Advanced-Pipeline)           | [`TsDefaultAdvancedPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/TsDefaultAdvancedPipeline.piper)   | Thread-safe Clinical Pipeline with degree-of and location-of relations, events, times, temporal relations, document creation time relations and coreferences. |
|                                                                                        |  |   |
|           [Thread-Safe Tokenizer](ctakes-core#Ts-Default-Tokenizer-Pipeline)           | [`TsDefaultTokenizerPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-core/src/user/resources/org/apache/ctakes/core/pipeline/TsDefaultTokenizerPipeline.piper)   | A small thread-safe tokenization pipeline.|

## Thread-Safe Partial Pipelines

Piper files containing partial pipelines that cannot run alone, but are intended to be included in full pipelines using the piper `load` command.  
Thread-Safe Annotation Engines and Writers are used in these partial pipelines.  

|                                       Name / Type                                        | Piper File  | Description  |
|:----------------------------------------------------------------------------------------:|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|
| [Thread-Safe Dictionary Sub-pipe](ctakes-dictionary-lookup-fast#Ts-Dictionary-Sub-Pipe)  | [`TsDictionarySubPipe`](https://github.com/apache/ctakes/blob/main/ctakes-clinical-pipeline/src/user/resources/org/apache/ctakes/dictionary/lookup/fast/pipeline/TsDictionarySubPipe.piper) | Thread-safe dictionary lookup sub-pipeline.|
|                                                                                          | |  |
| [Thread-Safe Attribute Cleartk Sub-pipe](ctakes-assertion#Ts-Attribute-Cleartk-Sub-Pipe) | [`TsAttributeCleartkSubPipe`](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/user/resources/org/apache/ctakes/assertion/pipeline/TsAttributeCleartkSubPipe.piper)  | Thread-safe default entity attributes processing sub-pipeline. |
|                                                                                          | |  |
|            [Thread-Safe Chunker Sub-pipe](ctakes-chunker#Ts-Chunker-Sub-Pipe)            | [`TsChunkerSubPipe`](https://github.com/apache/ctakes/blob/main/ctakes-chunker/src/user/resources/org/apache/ctakes/chunker/pipeline/TsChunkerSubPipe.piper)| Thread-safe default chunker processing sub-pipeline.   |
|                                                                                          | |  |
|     [Thread-Safe Relation Sub-pipe](ctakes-relation-extractor#Ts-Relation-Sub-Pipe)      | [`TsRelationSubPipe`](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/user/resources/org/apache/ctakes/relation/extractor/pipeline/TsRelationSubPipe.piper)| Thread-safe relation extraction sub-pipeline.  |
|          [Thread-Safe Temporal Sub-pipe](ctakes-temporal#Ts-Temporal-Sub-Pipe)           | [`TsTemporalSubPipe`](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/user/resources/org/apache/ctakes/temporal/pipeline/TsTemporalSubPipe.piper)| Thread-safe temporal processing sub-pipeline.  |
|            [Thread-Safe Coref Sub-pipe](ctakes-coreference#Ts-Coref-Sub-Pipe)            | [`TsCorefSubPipe`](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/TsCorefSubPipe.piper)| Thread-safe coreference processing sub-pipeline.   |

## Thread-Safe Pipelines with a Sectionizer

Piper files containing pipelines that detect Sections and Lists.  Thread-Safe Annotation Engines and Writers are used in these pipelines.  

|                                            Name / Type                                             | Piper File   | Description   |
|:--------------------------------------------------------------------------------------------------:|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
|       [Thread-Safe Sectioned Clinical](ctakes-clinical-pipeline#Ts-Sectioned-Fast-Pipeline)        | [`TsSectionedFastPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-clinical-pipeline/src/user/resources/org/apache/ctakes/clinical/pipeline/TsSectionedFastPipeline.piper)| A thread-safe plaintext document processing pipeline with UMLS entity lookup and entity assertion attributes, sections, paragraphs and lists. |
|                                                                                                    |  |   ||
|     [Thread-Safe Sectioned Relation](ctakes-relation-extractor#Ts-Sectioned-Relation-Pipeline)     | [`TsSectionedRelationPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/user/resources/org/apache/ctakes/relation/extractor/pipeline/TsSectionedRelationPipeline.piper) | Thread-safe Sectioned Pipeline with degree-of and location-of relations.  |
|          [Thread-Safe Sectioned Temporal](ctakes-temporal#Ts-Sectioned-Temporal-Pipeline)          | [`TsSectionedTemporalPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/user/resources/org/apache/ctakes/temporal/pipeline/TsSectionedTemporalPipeline.piper) | Thread-safe Sectioned Pipeline with events, times, temporal and event-doc creation time relations.|
|           [Thread-Safe Sectioned Coref](ctakes-coreference#Ts-Sectioned-Coref-Pipeline)            | [`TsSectionedRelationCorefPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/TsSectionedCorefPipeline.piper) | Thread-safe Sectioned Pipeline with coreference resolution.   |
|                                                                                                    |  |   |   |
| [Thread-Safe Sectioned Relation Temporal](ctakes-temporal#Ts-Sectioned-Relation-Temporal-Pipeline) | [`TsSectionedRelationTemporalPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/user/resources/org/apache/ctakes/temporal/pipeline/TsSectionedRelationTemporalPipeline.piper) | Thread-safe Sectioned Pipeline with degree-of, location-of, events, times, temporal and event-doc creation time relations.|
|  [Thread-Safe Sectioned Relation Coref](ctakes-coreference#Ts-Sectioned-Relation-Coref-Pipeline)   | [`TsSectionedRelationCorefPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/TsSectionedRelationCorefPipeline.piper) | Thread-safe Sectioned Pipeline with degree-of and location-of relations and coreferences. |
|  [Thread-Safe Sectioned Temporal Coref](ctakes-coreference#Ts-Sectioned-Temporal-Coref-Pipeline)   | [`TsSectionedTemporalCorefPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/TsSectionedTemporalCorefPipeline.piper) | Thread-safe Sectioned Pipeline with events, times, temporal relations and document creation time relations and coreferences. |
|          [Thread-Safe Sectioned Full](ctakes-coreference#Ts-Sectioned-Advanced-Pipeline)           | [`TsSectionedAdvancedPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/TsSectionedAdvancedPipeline.piper)  | Thread-safe Sectioned Pipeline with _all of the above_.   |
|                                                                                                    |  |   |
|                  [Thread-Safe Tokenizer](ctakes-core#Ts-Full-Tokenizer-Pipeline)                   | [`TsFullTokenizerPipeline`](https://github.com/apache/ctakes/blob/main/ctakes-core/src/user/resources/org/apache/ctakes/core/pipeline/TsFullTokenizerPipeline.piper) | A small thread-safe tokenization pipeline with sections, paragraphs and lists.|

