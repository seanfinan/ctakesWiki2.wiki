# ctakes-clinical-pipeline


The [Default Clinical Pipeline](Introduction-to-Pipelines#Default-Clinical-Pipeline) produces the most commonly desired output from cTAKES.  
This includes annotations for Anatomical sites, Signs/Symptoms,
Procedures, Diseases/Disorders and Medications.
For each annotation there are normalized UMLS CUIs, plus values for negation, uncertainty and subject.  
The Default Clinical Pipeline is a great place for the new user of a binary installation to start.
New developers should look at the ctakes-examples project to start.

 
[Piper Files](#Piper-Files)


---
## Piper Files

### Default Fast Pipeline
<details>
<summary> Commands and parameters to create a plaintext document processing pipeline with UMLS entity lookup.</summary>

[Default Fast Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-clinical-pipeline/src/user/resources/org/apache/ctakes/clinical/pipeline/DefaultFastPipeline.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a plaintext document processing pipeline with UMLS entity lookup. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Write nice big banners when ctakes starts and finishes. }}$<br>
> $\textcolor{olive}{\textsf{set}}$ $\textcolor{purple}{\textsf{WriteBanner}}$= $\textcolor{violet}{\textsf{yes}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Load a simple token processing pipeline from another pipeline file }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [DefaultTokenizerPipeline](../core/ctakes-core.md#Default-Tokenizer-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add non-core annotators }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{ContextDependentTokenizerAnnotator}}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{POSTagger}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add Chunkers }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [ChunkerSubPipe](ctakes-chunker#Chunker-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Default fast dictionary lookup }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [DictionarySubPipe](ctakes-dictionary-lookup-fast#Dictionary-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add Cleartk Entity Attribute annotators }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [AttributeCleartkSubPipe](ctakes-assertion#Attribute-Cleartk-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Log run time stats and completion }}$<br>
> $\textcolor{green}{\textsf{addLast}}$ $\textcolor{blue}{\textsf{util.log.FinishedLogger}}$<br>
> <br>
</details>


### Sectioned Fast Pipeline
<details>
<summary> Commands and parameters to create a plaintext document processing pipeline with Sections, paragraphs and lists.</summary>

[Sectioned Fast Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-clinical-pipeline/src/user/resources/org/apache/ctakes/clinical/pipeline/SectionedFastPipeline.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a plaintext document processing pipeline with Sections, paragraphs and lists. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Advanced Tokenization: Regex sectionization, Paragraphs, Lists }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [FullTokenizerPipeline](../core/ctakes-core.md#Full-Tokenizer-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add non-core annotators }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{ContextDependentTokenizerAnnotator}}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{POSTagger}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add Chunkers }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [ChunkerSubPipe](ctakes-chunker#Chunker-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Default fast dictionary lookup }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [DictionarySubPipe](ctakes-dictionary-lookup-fast#Dictionary-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add Cleartk Entity Attribute annotators }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [AttributeCleartkSubPipe](ctakes-assertion#Attribute-Cleartk-Sub-Pipe)<br>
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
> $\textcolor{magenta}{\textsf{load}}$ [TsDefaultTokenizerPipeline](../core/ctakes-core.md#Ts-Default-Tokenizer-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add non-core annotators }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{ContextDependentTokenizerAnnotator}}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{POSTagger}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add Chunkers }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsChunkerSubPipe](ctakes-chunker#Ts-Chunker-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Default fast dictionary lookup }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsDictionarySubPipe](ctakes-dictionary-lookup-fast#Ts-Dictionary-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add Cleartk Entity Attribute annotators }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsAttributeCleartkSubPipe](ctakes-assertion#Ts-Attribute-Cleartk-Sub-Pipe)<br>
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
> $\textcolor{magenta}{\textsf{load}}$ [TsFullTokenizerPipeline](../core/ctakes-core.md#Ts-Full-Tokenizer-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add non-core annotators }}$<br>
> $\textcolor{green}{\textsf{add}}$ $\textcolor{blue}{\textsf{ContextDependentTokenizerAnnotator}}$<br>
> $\textcolor{green}{\textsf{addDescription}}$ $\textcolor{blue}{\textsf{POSTagger}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add Chunkers }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsChunkerSubPipe](ctakes-chunker#Ts-Chunker-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Default fast dictionary lookup }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsDictionarySubPipe](ctakes-dictionary-lookup-fast#Ts-Dictionary-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add Cleartk Entity Attribute annotators }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [TsAttributeCleartkSubPipe](ctakes-assertion#Ts-Attribute-Cleartk-Sub-Pipe)<br>
</details>


