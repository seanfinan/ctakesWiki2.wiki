Apache cTAKES has a collection of different code modules, each handling different aspects of clinical NLP.

Below is a list of cTAKES code modules.
Click on the Module Name to learn more about it.

| Module Name  | Purpose or Description                                                                     |
|--------------|--------------------------------------------------------------------------------------------|
| [ctakes-assertion](ctakes-assertion) | Determines mention real-world status, such as negated, uncertain or used in a generic way. |
| [ctakes-assertion-zoner](ctakes-assertion-zoner)|                                                                                            |
| [ctakes-chunker](ctakes-chunker)| Identifies multi-token chunks, such as noun phrases and verb phrases.                      |
| [ctakes-clinical-pipeline](ctakes-clinical-pipeline)| A [piper file](Piper-Files) with a pipeline for commonly desired information.  Deprecated. |
| [ctakes-constituency-parser](ctakes-constituency-parser)| Adds terminal treebank nodes, required for coreferences.                                   |
| [ctakes-context-tokenizer](ctakes-context-tokenizer)| Creates special token types such as dates and fractions.                                   |
| [ctakes-core](ctakes-core)| Code and resources required by all or most other cTAKES modules.                           |
| [ctakes-coreference](ctakes-coreference)| Identifies mentions that refer to the same real-world entity.                              |
| [ctakes-dependency-parser](ctakes-dependency-parser)| Finds dependencies between words.                                                          |
| [ctakes-dictionary-lookup](ctakes-dictionary-lookup)| Finds entries of text provided in dictionaries.  Deprecated.                               |
| [ctakes-dictionary-lookup-fast](ctakes-dictionary-lookup-fast)| Identifies terms in text and normalizes them to codes in an ontology.                      |
| [ctakes-distribution](ctakes-distribution)| Builds a binary installation of the cTAKES application.                                    |
| [ctakes-dockhand](ctakes-dockhand)| Small Installation tool.                                                                   |
| [ctakes-drug-ner](ctakes-drug-ner)| Identifies attributes of drug mentions.  Deprecated.                                       |
| [ctakes-examples](ctakes-examples)| Examples of code, resources, and [piper files](Piper-Files).                               |
| [ctakes-fhir](ctakes-fhir)| Read and Writes basic [FHIR](https://www.hl7.org/fhir) R2 files.                           |
| [ctakes-gui](ctakes-gui)| Code used for cTAKES GUI tools.                                                            |
| [ctakes-lvg](ctakes-lvg)| Creates lexical variants.  Deprecated.                                                     |
| [ctakes-mastif-zoner](ctakes-mastif-zoner)|                                                                                            |
| [ctakes-ne-contexts](ctakes-ne-contexts)| Provides a mechanism for examining the context of existing annotations.                    |
| [ctakes-pbj](ctakes-pbj)| A Python Bridge to Java.                                                                   |
| [ctakes-pos-tagger](ctakes-pos-tagger)| A UIMA wrapper around the popular OpenNLP part-of-speech tagger.                           |
| [ctakes-preprocessor](ctakes-preprocessor)| A usable CDA sectionizer.  Deprecated.                                                     |
| [ctakes-regression-test](ctakes-regression-test)| Old tests.  Deprecated.                                                                    |
| [ctakes-relation-extractor](ctakes-relation-extractor)| Identifies relations between certain events, entities, and modifiers.                      |
| [ctakes-side-effect](ctakes-side-effect)| Extracts physician-asserted drug side effects.                                             |
| [ctakes-smoking-status](ctakes-smoking-status)| Identifies patient smoking status.                                                         |
| [ctakes-template-filler](ctakes-template-filler)| Copy attributes from one annotation to another.  Deprecated.                               |
| [ctakes-temporal](ctakes-temporal)| Identifies events, temporal expressions, and their relations on a timeline.                |
| [ctakes-tiny-rest](ctakes-tiny-rest)| Tiny example rest service.                                                                 |
| [ctakes-type-system](ctakes-type-system)| Represents common clinical elements, document elements, and stsandard NLP elements.        |
| [ctakes-utils](ctakes-utils)| Utilities for old code.  Deprecated.                                                       |
| [ctakes-web-rest](ctakes-web-rest)| Builds a standalone product, Apache cTaKES Web REST.                                       |
| [ctakes-ytex](ctakes-ytex)| Alternatives for some basic annotators.  Deprecated.                                       |
| [ctakes-ytex-uima](ctakes-ytex-uima)| Alternatives for some basic annotators.  Deprecated.                                       |
| [ctakes-ytex-web](ctakes-ytex-web)| Simple Web application for basic NLP tasks.  Deprecated.                                   |
