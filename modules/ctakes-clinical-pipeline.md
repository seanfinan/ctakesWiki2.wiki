
The [Default Clinical Pipeline](Introduction-to-Pipelines#Default-Clinical-Pipeline) produces the most commonly desired output from cTAKES.  
This includes annotations for Anatomical sites, Signs/Symptoms,
Procedures, Diseases/Disorders and Medications.
For each annotation there are normalized UMLS CUIs, plus values for negation, uncertainty and subject.  
The Default ClinicalPipeline is a great place for the new user of a binary installation to start.
New developers should look at the ctakes-examples project to start.


[Annotation Engines](#Annotation-Engines)  
[Piper Files](#Piper-Files)


---
## Annotation Engines

### Extraction Prepper
<details>
<summary>Assigns IDs and Canonical text to Identified Annotations.</summary>

**Source class:** [```ExtractionPrepAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-clinical-pipeline/src/main/java/org/apache/ctakes/clinicalpipeline/ae/ExtractionPrepAnnotator.java)  
**Source package:** ```org.apache.ctakes.clinicalpipeline.ae```  
**Parent class:** ```org.apache.uima.analysis_component.JCasAnnotator_ImplBase```  
**Dependencies:** Section, Identified Annotation  

No available configuration parameters.  

</details>


---
## Piper Files

### Default Clinical Pipeline
<details>
<summary> Commands and parameters to create a plaintext document processing pipeline with UMLS entity lookup.</summary>

[Default Clinical Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-clinical-pipeline/src/user/resources/org/apache/ctakes/clinical/pipeline/DefaultFastPipeline.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a plaintext document processing pipeline with UMLS entity lookup. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Write nice big banners when ctakes starts and finishes. }}$<br>
> $\textcolor{olive}{\textbf{set}}$ $\textcolor{purple}{\textbf{WriteBanner}}$= $\textcolor{violet}{\textsf{yes}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Load a simple token processing pipeline from another pipeline file }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [DefaultTokenizerPipeline](../core/ctakes-core.md#Default-Tokenizer-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add non-core annotators }}$<br>
> $\textcolor{green}{\textbf{add}}$ [ContextDependentTokenizerAnnotator](ctakes-context-tokenizer#Context-Dependent-Annotator)<br>
> $\textcolor{green}{\textbf{addDescription}}$ [POSTagger](ctakes-pos-tagger#Part-of-Speech-Tagger)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add Chunkers }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [ChunkerSubPipe](ctakes-chunker#Chunker-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Default fast dictionary lookup }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [DictionarySubPipe](ctakes-dictionary-lookup-fast#Dictionary-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add Cleartk Entity Attribute annotators }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [AttributeCleartkSubPipe](ctakes-assertion#Attribute-Cleartk-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Log run time stats and completion }}$<br>
> $\textcolor{green}{\textbf{addLast}}$ $\textcolor{blue}{\textsf{util.log.FinishedLogger}}$<br>
> <br>
</details>


### Sectionizing Clinical Pipeline
<details>
<summary> Commands and parameters to create a plaintext document processing pipeline with Sections, paragraphs and lists.</summary>

[Sectionizing Clinical Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-clinical-pipeline/src/user/resources/org/apache/ctakes/clinical/pipeline/SectionedFastPipeline.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a plaintext document processing pipeline with Sections, paragraphs and lists. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Advanced Tokenization: Regex sectionization, Paragraphs, Lists }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [FullTokenizerPipeline](../core/ctakes-core.md#Full-Tokenizer-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add non-core annotators }}$<br>
> $\textcolor{green}{\textbf{add}}$ [ContextDependentTokenizerAnnotator](ctakes-context-tokenizer#Context-Dependent-Annotator)<br>
> $\textcolor{green}{\textbf{addDescription}}$ [POSTagger](ctakes-pos-tagger#Part-of-Speech-Tagger)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add Chunkers }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [ChunkerSubPipe](ctakes-chunker#Chunker-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Default fast dictionary lookup }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [DictionarySubPipe](ctakes-dictionary-lookup-fast#Dictionary-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add Cleartk Entity Attribute annotators }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [AttributeCleartkSubPipe](ctakes-assertion#Attribute-Cleartk-Sub-Pipe)<br>
</details>


### Ts Default Fast Pipeline
<details>
<summary> Commands and parameters to create a thread-safe plaintext document processing pipeline with UMLS lookup.</summary>

[Ts Default Fast Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-clinical-pipeline/src/user/resources/org/apache/ctakes/clinical/pipeline/TsDefaultFastPipeline.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a thread-safe plaintext document processing pipeline with UMLS lookup. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// set the thread count }}$<br>
> threads 3<br>
> <br>
> $\textcolor{gray}{\textsf{// Load a simple token processing pipeline from another pipeline file }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsDefaultTokenizerPipeline](../core/ctakes-core.md#Ts-Default-Tokenizer-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add non-core annotators }}$<br>
> $\textcolor{green}{\textbf{add}}$ [ContextDependentTokenizerAnnotator](ctakes-context-tokenizer#Context-Dependent-Annotator)<br>
> $\textcolor{green}{\textbf{addDescription}}$ [POSTagger](ctakes-pos-tagger#Part-of-Speech-Tagger)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add Chunkers }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsChunkerSubPipe](ctakes-chunker#Ts-Chunker-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Default fast dictionary lookup }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsDictionarySubPipe](ctakes-dictionary-lookup-fast#Ts-Dictionary-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add Cleartk Entity Attribute annotators }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsAttributeCleartkSubPipe](ctakes-assertion#Ts-Attribute-Cleartk-Sub-Pipe)<br>
</details>


### Ts Sectioned Fast Pipeline
<details>
<summary> Commands and parameters to create a thread-safe plaintext document processing pipeline with Sections, paragraphs and lists.</summary>

[Ts Sectioned Fast Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-clinical-pipeline/src/user/resources/org/apache/ctakes/clinical/pipeline/TsSectionedFastPipeline.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a thread-safe plaintext document processing pipeline with Sections, paragraphs and lists. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// set the thread count }}$<br>
> threads 3<br>
> <br>
> $\textcolor{gray}{\textsf{// Advanced Tokenization: Regex sectionization, Paragraphs, Lists }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsFullTokenizerPipeline](../core/ctakes-core.md#Ts-Full-Tokenizer-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add non-core annotators }}$<br>
> $\textcolor{green}{\textbf{add}}$ [ContextDependentTokenizerAnnotator](ctakes-context-tokenizer#Context-Dependent-Annotator)<br>
> $\textcolor{green}{\textbf{addDescription}}$ [POSTagger](ctakes-pos-tagger#Part-of-Speech-Tagger)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add Chunkers }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsChunkerSubPipe](ctakes-chunker#Ts-Chunker-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Default fast dictionary lookup }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsDictionarySubPipe](ctakes-dictionary-lookup-fast#Ts-Dictionary-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add Cleartk Entity Attribute annotators }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsAttributeCleartkSubPipe](ctakes-assertion#Ts-Attribute-Cleartk-Sub-Pipe)<br>
</details>


