
Provides a UIMA wrapper around the popular OpenNLP part-of-speech tagger.  
The UIMA examples project provides a default wrapper from which we have borrowed liberally.
We have created our own wrapper so that it will work better with our type system and to add features and supporting components.
 

> 
[Collection Readers](#Collection-Readers)  
[Annotation Engines](#Annotation-Engines)  


---
## Collection Readers

### OpenNLP POS Reader
<details>
<summary>Reads in part-of-speech training/test data in the OpenNLP format.</summary>

**Source class:** [```OpenNLPPOSCollectionReader```](https://github.com/apache/ctakes/blob/main/ctakes-pos-tagger/src/main/java/org/apache/ctakes/postagger/OpenNLPPOSCollectionReader.java)  
**Source package:** ```org.apache.ctakes.postagger```  
**Parent class:** ```org.apache.uima.collection.CollectionReader_ImplBase```  
**Products:** Base Token, Sentence  

No available configuration parameters.  

</details>


---
## Annotation Engines

### ClearNLP POS Tagger
<details>
<summary>Adds Parts of Speech to Annotations.</summary>

**Source class:** [```ClearNLPPOSTaggerAE```](https://github.com/apache/ctakes/blob/main/ctakes-pos-tagger/src/main/java/org/apache/ctakes/postagger/ClearNLPPOSTaggerAE.java)  
**Source package:** ```org.apache.ctakes.postagger```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Sentence, Base Token  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|POSModelFileName|This parameter provides the file name of the Clear POS model required by the factory method provided by ClearNLPUtil.  If not specified, this analysis engine will use a default model from the resources directory|URI|Yes||

</details>


### Part of Speech Tagger
<details>
<summary>Annotate Parts of Speech.</summary>

**Source class:** [```POSTagger```](https://github.com/apache/ctakes/blob/main/ctakes-pos-tagger/src/main/java/org/apache/ctakes/postagger/POSTagger.java)  
**Source package:** ```org.apache.ctakes.postagger```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Section, Sentence, Base Token  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|PosModelFile|Model file for OpenNLP POS tagger|String|No|org/apache/ctakes/postagger/models/ mayo-pos.zip|

</details>


### Thread safe Part of Speech Tagger
<details>
<summary>Annotate Parts of Speech.</summary>

**Source class:** [```ThreadSafePosTagger```](https://github.com/apache/ctakes/blob/main/ctakes-pos-tagger/src/main/java/org/apache/ctakes/postagger/concurrent/ThreadSafePosTagger.java)  
**Source package:** ```org.apache.ctakes.postagger.concurrent```  
**Parent class:** [```org.apache.ctakes.postagger.POSTagger```](https://github.com/apache/ctakes/blob/main/ctakes-pos-tagger/src/main/java/org/apache/ctakes/postagger/POSTagger.java)  
**Dependencies:** Section, Sentence, Base Token  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|PosModelFile|Model file for OpenNLP POS tagger|String|No|org/apache/ctakes/postagger/models/ mayo-pos.zip|

</details>


