
In cTAKES when we refer to a "chunker" we often mean a shallow parser, i.e. a component that tags noun phrases, verb phrases, etc.  
This project provides a [Apache UIMA](https://uima.apache.org/) wrapper around the popular [Apache OpenNLP](https://opennlp.apache.org/) chunker. 

> 
[Annotation Engines](#Annotation-Engines)  
[Utilities](#Utilities)  
[Piper Files](#Piper-Files)


---
## Annotation Engines

### Chunker
<details>
<summary>Annotator that generates chunks of any kind as specified by the chunker model and the chunk creator.</summary>

**Source class:** [```Chunker```](https://github.com/apache/ctakes/blob/main/ctakes-chunker/src/main/java/org/apache/ctakes/chunker/ae/Chunker.java)  
**Source package:** ```org.apache.ctakes.chunker.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Sentence, Base Token  
**Products:** Chunk  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|ChunkCreatorClass|The class that will create the chunks|String|No|org.apache.ctakes.chunker.ae. DefaultChunkCreator|
|ChunkerModelFile|Model file for OpenNLP chunker|String|No|org/apache/ctakes/chunker/models/ chunker-model.zip|

</details>


### Thread safe Chunker
<details>
<summary>Annotator that generates chunks of any kind as specified by the chunker model and the chunk creator.</summary>

**Source class:** [```ThreadSafeChunker```](https://github.com/apache/ctakes/blob/main/ctakes-chunker/src/main/java/org/apache/ctakes/chunker/concurrent/ThreadSafeChunker.java)  
**Source package:** ```org.apache.ctakes.chunker.concurrent```  
**Parent class:** [```org.apache.ctakes.chunker.ae.Chunker```](https://github.com/apache/ctakes/blob/main/ctakes-chunker/src/main/java/org/apache/ctakes/chunker/ae/Chunker.java)  
**Dependencies:** Sentence, Base Token  
**Products:** Chunk  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|ChunkCreatorClass|The class that will create the chunks|String|No|org.apache.ctakes.chunker.ae. DefaultChunkCreator|
|ChunkerModelFile|Model file for OpenNLP chunker|String|No|org/apache/ctakes/chunker/models/ chunker-model.zip|

</details>


---
## Utilities

### Chunk Adjuster
<details>
<summary>Annotator that uses a pattern and a rule about that pattern to adjust certain annotations.</summary>

**Source class:** [```ChunkAdjuster```](https://github.com/apache/ctakes/blob/main/ctakes-chunker/src/main/java/org/apache/ctakes/chunker/ae/adjuster/ChunkAdjuster.java)  
**Source package:** ```org.apache.ctakes.chunker.ae.adjuster```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Sentence, Chunk  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|ChunkPattern|The pattern of chunks that trigger an adjustment|String[]|Yes||
|IndexOfTokenToInclude|The index of the token in the pattern to extend to the end offset|int|Yes||

</details>


---
## Piper Files

### Chunker Sub Pipe
<details>
<summary> Commands and parameters to create a default chunker processing sub-pipeline.</summary>

[Chunker Sub Pipe](https://github.com/apache/ctakes/blob/main/ctakes-chunker/src/user/resources/org/apache/ctakes/chunker/pipeline/ChunkerSubPipe.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a default chunker processing sub-pipeline. }}$<br>
> $\textcolor{gray}{\textsf{//  This is not a full pipeline. }}$<br>
> <br>
> $\textcolor{green}{\textbf{add}}$ [Chunker](ctakes-chunker#Chunker)<br>
> $\textcolor{green}{\textbf{addDescription}}$ $\textcolor{blue}{\textsf{adjuster.ChunkAdjuster}}$ NP,NP 1<br>
> $\textcolor{green}{\textbf{addDescription}}$ $\textcolor{blue}{\textsf{adjuster.ChunkAdjuster}}$ NP,PP,NP 2<br>
</details>


### Ts Chunker Sub Pipe
<details>
<summary> Commands and parameters to create a thread-safe default chunker processing sub-pipeline.</summary>

[Ts Chunker Sub Pipe](https://github.com/apache/ctakes/blob/main/ctakes-chunker/src/user/resources/org/apache/ctakes/chunker/pipeline/TsChunkerSubPipe.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a thread-safe default chunker processing sub-pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// This is not a full pipeline. }}$<br>
> <br>
> $\textcolor{green}{\textbf{add}}$ $\textcolor{blue}{\textsf{concurrent.ThreadSafeChunker}}$<br>
> $\textcolor{green}{\textbf{addDescription}}$ $\textcolor{blue}{\textsf{adjuster.ChunkAdjuster}}$ NP,NP 1<br>
> $\textcolor{green}{\textbf{addDescription}}$ $\textcolor{blue}{\textsf{adjuster.ChunkAdjuster}}$ NP,PP,NP 2<br>
</details>


