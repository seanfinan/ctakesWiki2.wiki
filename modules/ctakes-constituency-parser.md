[Annotation Engines](#Annotation-Engines)  
[Output Writers](#Output-Writers)  


---
## Annotation Engines

### Constituency Parser
<details>
<summary>Adds Terminal Treebank Nodes, necessary for Coreference Markables.</summary>

**Source class:** [```ConstituencyParser```](https://github.com/apache/ctakes/blob/main/ctakes-constituency-parser/src/main/java/org/apache/ctakes/constituency/parser/ae/ConstituencyParser.java)  
**Source package:** ```org.apache.ctakes.constituency.parser.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Document Id, Sentence  
**Products:** Tree Node  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|MaxTokens|The token limit for sentences we actually parse. Longer sentences will be ignored.|int|No||
|MODEL_FILENAME|File containing the opennlp-trained parser model|String|No|org/apache/ctakes/constituency/parser/models/ sharpacq-3.1.bin|

</details>


### Parser Evaluator
<details>
<summary>..</summary>

**Source class:** [```ParserEvaluationAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-constituency-parser/src/main/java/org/apache/ctakes/constituency/parser/ae/ParserEvaluationAnnotator.java)  
**Source package:** ```org.apache.ctakes.constituency.parser.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|ParserModel|Parser model file to use for parsing|File|No|org/apache/ctakes/constituency/parser/models/ sharpacqwsj.bin|

</details>


### Thread safe Constituency Parser
<details>
<summary>Adds Terminal Treebank Nodes, necessary for Coreference Markables.</summary>

**Source class:** [```ThreadSafeConstituencyParser```](https://github.com/apache/ctakes/blob/main/ctakes-constituency-parser/src/main/java/org/apache/ctakes/constituency/parser/concurrent/ThreadSafeConstituencyParser.java)  
**Source package:** ```org.apache.ctakes.constituency.parser.concurrent```  
**Parent class:** [```org.apache.ctakes.constituency.parser.ae.ConstituencyParser```](https://github.com/apache/ctakes/blob/main/ctakes-constituency-parser/src/main/java/org/apache/ctakes/constituency/parser/ae/ConstituencyParser.java)  
**Dependencies:** Document Id, Sentence  
**Products:** Tree Node  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|MaxTokens|The token limit for sentences we actually parse. Longer sentences will be ignored.|int|No||
|MODEL_FILENAME|File containing the opennlp-trained parser model|String|No|org/apache/ctakes/constituency/parser/models/ sharpacq-3.1.bin|

</details>


---
## Output Writers

### Parser Tree Writer
<details>
<summary>Writes information about TreeBank Nodes to file.</summary>

**Source class:** [```ParserTreeWriterConsumer```](https://github.com/apache/ctakes/blob/main/ctakes-constituency-parser/src/main/java/org/apache/ctakes/constituency/parser/uima/co/ParserTreeWriterConsumer.java)  
**Source package:** ```org.apache.ctakes.constituency.parser.uima.co```  
**Parent class:** ```org.apache.uima.collection.CasConsumer_ImplBase```  

No available configuration parameters.  

</details>


