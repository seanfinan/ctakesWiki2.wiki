
The relation extractor is designed to annotation relations between certain Event, Entity and Modifier annotations.  
There are currently models trained for detecting body site and severity using machine learning with a model trained on manually annotated clinical data.

> 
[Collection Readers](#Collection-Readers)  
[Annotation Engines](#Annotation-Engines)  
[Utilities](#Utilities)  
[Piper Files](#Piper-Files)


---
## Collection Readers

### XMI Reader (3)
<details>
<summary>Reads document texts and annotations from XMI files specified in a provided list.</summary>

**Source class:** [```XMIReader```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/eval/XMIReader.java)  
**Source package:** ```org.apache.ctakes.relationextractor.eval```  
**Parent class:** ```org.apache.uima.fit.component.JCasCollectionReader_ImplBase```  
**Products:** Document Id  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|files|The XMI files to be loaded|List|Yes||

</details>


---
## Annotation Engines

### Causal Relation Annotator
<details>
<summary>Annotates Causal relations in sentences.</summary>

**Source class:** [```CausesBringsAboutRelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/CausesBringsAboutRelationExtractorAnnotator.java)  
**Source package:** ```org.apache.ctakes.relationextractor.ae```  
**Parent class:** [```org.apache.ctakes.relationextractor.ae.RelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/RelationExtractorAnnotator.java)  
**Dependencies:** Sentence, Identified Annotation  
**Products:** Generic Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||

</details>


### Degree of Annotator
<details>
<summary>Annotates Degree Of relations.</summary>

**Source class:** [```DegreeOfRelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/DegreeOfRelationExtractorAnnotator.java)  
**Source package:** ```org.apache.ctakes.relationextractor.ae```  
**Parent class:** [```org.apache.ctakes.relationextractor.ae.RelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/RelationExtractorAnnotator.java)  
**Dependencies:** Sentence, Identified Annotation  
**Products:** Degree Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||

</details>


### Degree of Annotator 1
<details>
<summary>Annotates Degree Of relations in sentences containing a single entity mention of a valid degree_of type and a single modifier.</summary>

**Source class:** [```Baseline1DegreeOfRelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/baselines/Baseline1DegreeOfRelationExtractorAnnotator.java)  
**Source package:** ```org.apache.ctakes.relationextractor.ae.baselines```  
**Parent class:** [```org.apache.ctakes.relationextractor.ae.DegreeOfRelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/DegreeOfRelationExtractorAnnotator.java)  
**Dependencies:** Sentence, Identified Annotation  
**Products:** Degree Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||

</details>


### Degree of Annotator 2
<details>
<summary>Annotates Degree Of relations between two shortest-distance entities in sentences with multiple modifiers.</summary>

**Source class:** [```Baseline2DegreeOfRelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/baselines/Baseline2DegreeOfRelationExtractorAnnotator.java)  
**Source package:** ```org.apache.ctakes.relationextractor.ae.baselines```  
**Parent class:** [```org.apache.ctakes.relationextractor.ae.RelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/RelationExtractorAnnotator.java)  
**Dependencies:** Sentence, Identified Annotation  
**Products:** Degree Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||

</details>


### Degree of Annotator 3
<details>
<summary>Annotates Degree Of relations between two shortest-distance entities in sentences as long as there is no intervening modifier.</summary>

**Source class:** [```Baseline3DegreeOfRelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/baselines/Baseline3DegreeOfRelationExtractorAnnotator.java)  
**Source package:** ```org.apache.ctakes.relationextractor.ae.baselines```  
**Parent class:** [```org.apache.ctakes.relationextractor.ae.RelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/RelationExtractorAnnotator.java)  
**Dependencies:** Sentence, Identified Annotation  
**Products:** Degree Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||

</details>


### Degree of Annotator 4
<details>
<summary>Annotates Degree Of relations between two entities whenever they are enclosed within the same noun phrase.</summary>

**Source class:** [```Baseline4DegreeOfRelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/baselines/Baseline4DegreeOfRelationExtractorAnnotator.java)  
**Source package:** ```org.apache.ctakes.relationextractor.ae.baselines```  
**Parent class:** [```org.apache.ctakes.relationextractor.ae.DegreeOfRelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/DegreeOfRelationExtractorAnnotator.java)  
**Dependencies:** Sentence, Identified Annotation  
**Products:** Degree Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||

</details>


### Location of Annotator
<details>
<summary>Annotates Location Of relations.</summary>

**Source class:** [```LocationOfRelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/LocationOfRelationExtractorAnnotator.java)  
**Source package:** ```org.apache.ctakes.relationextractor.ae```  
**Parent class:** [```org.apache.ctakes.relationextractor.ae.RelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/RelationExtractorAnnotator.java)  
**Dependencies:** Sentence, Identified Annotation  
**Products:** Location Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||

</details>


### Location of Annotator
<details>
<summary>Annotates Location Of relations.</summary>

**Source class:** [```ThreadSafeLocationExtractor```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/concurrent/ThreadSafeLocationExtractor.java)  
**Source package:** ```org.apache.ctakes.relationextractor.concurrent```  
**Parent class:** [```org.apache.ctakes.relationextractor.ae.LocationOfRelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/LocationOfRelationExtractorAnnotator.java)  
**Dependencies:** Sentence, Identified Annotation  
**Products:** Location Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||

</details>


### Location of Annotator 1
<details>
<summary>Annotates Location Of relations in sentences containing exactly two entities (where the entities are of the correct types).</summary>

**Source class:** [```Baseline1EntityMentionPairRelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/baselines/Baseline1EntityMentionPairRelationExtractorAnnotator.java)  
**Source package:** ```org.apache.ctakes.relationextractor.ae.baselines```  
**Parent class:** [```org.apache.ctakes.relationextractor.ae.RelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/RelationExtractorAnnotator.java)  
**Dependencies:** Sentence, Identified Annotation  
**Products:** Location Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||

</details>


### Location of Annotator 2
<details>
<summary>Annotates Location Of relations in sentences containing with multiple anatomical sites.</summary>

**Source class:** [```Baseline2EntityMentionPairRelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/baselines/Baseline2EntityMentionPairRelationExtractorAnnotator.java)  
**Source package:** ```org.apache.ctakes.relationextractor.ae.baselines```  
**Parent class:** [```org.apache.ctakes.relationextractor.ae.RelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/RelationExtractorAnnotator.java)  
**Dependencies:** Sentence, Identified Annotation  
**Products:** Location Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||

</details>


### Location of Annotator 3
<details>
<summary>Links each anatomical site with the closest entity of a type that's suitable for location_of, as long as there is no intervening anatomical site.</summary>

**Source class:** [```Baseline3EntityMentionPairRelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/baselines/Baseline3EntityMentionPairRelationExtractorAnnotator.java)  
**Source package:** ```org.apache.ctakes.relationextractor.ae.baselines```  
**Parent class:** [```org.apache.ctakes.relationextractor.ae.RelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/RelationExtractorAnnotator.java)  
**Dependencies:** Sentence, Identified Annotation  
**Products:** Location Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||

</details>


### Location of Annotator 4
<details>
<summary>Annotates Location Of relations between two entities whenever they are enclosed within the same noun phrase.</summary>

**Source class:** [```Baseline4EntityMentionPairRelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/baselines/Baseline4EntityMentionPairRelationExtractorAnnotator.java)  
**Source package:** ```org.apache.ctakes.relationextractor.ae.baselines```  
**Parent class:** [```org.apache.ctakes.relationextractor.ae.RelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/RelationExtractorAnnotator.java)  
**Dependencies:** Sentence, Identified Annotation  
**Products:** Location Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||

</details>


### Manages / Treats Annotator
<details>
<summary>Annotates Manages / Treats relations.</summary>

**Source class:** [```ManagesTreatsRelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/ManagesTreatsRelationExtractorAnnotator.java)  
**Source package:** ```org.apache.ctakes.relationextractor.ae```  
**Parent class:** [```org.apache.ctakes.relationextractor.ae.RelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/RelationExtractorAnnotator.java)  
**Dependencies:** Sentence, Identified Annotation  
**Products:** Generic Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||

</details>


### Manifestation of Annotator
<details>
<summary>Annotates Manifestation Of relations.</summary>

**Source class:** [```ManifestationOfRelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/ManifestationOfRelationExtractorAnnotator.java)  
**Source package:** ```org.apache.ctakes.relationextractor.ae```  
**Parent class:** [```org.apache.ctakes.relationextractor.ae.RelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/RelationExtractorAnnotator.java)  
**Dependencies:** Sentence, Identified Annotation  
**Products:** Generic Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||

</details>


### Modifier Extractor
<details>
<summary>Annotates Modifiers and Chunks.</summary>

**Source class:** [```ModifierExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/ModifierExtractorAnnotator.java)  
**Source package:** ```org.apache.ctakes.relationextractor.ae```  
**Parent class:** ```org.cleartk.ml.CleartkAnnotator```  
**Dependencies:** Base Token, Sentence  
**Products:** Identified Annotation, Chunk  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||

</details>


### Thread safe Degree of Annotator
<details>
<summary>Annotates Degree Of relations.</summary>

**Source class:** [```ThreadSafeDegreeExtractor```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/concurrent/ThreadSafeDegreeExtractor.java)  
**Source package:** ```org.apache.ctakes.relationextractor.concurrent```  
**Parent class:** [```org.apache.ctakes.relationextractor.ae.DegreeOfRelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/DegreeOfRelationExtractorAnnotator.java)  
**Dependencies:** Sentence, Identified Annotation  
**Products:** Degree Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||

</details>


### Thread safe Modifier Extractor
<details>
<summary>Annotates Modifiers and Chunks.</summary>

**Source class:** [```ThreadSafeModifierExtractor```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/concurrent/ThreadSafeModifierExtractor.java)  
**Source package:** ```org.apache.ctakes.relationextractor.concurrent```  
**Parent class:** [```org.apache.ctakes.relationextractor.ae.ModifierExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/ModifierExtractorAnnotator.java)  
**Dependencies:** Base Token, Sentence  
**Products:** Identified Annotation, Chunk  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||

</details>


---
## Utilities

### Anafora XML Reader (Metastasis)
<details>
<summary>Reads annotations from DeepPhe schema Anafora XML files in a directory.</summary>

**Source class:** [```MetastasisAnaforaXMLReader```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/metastasis/MetastasisAnaforaXMLReader.java)  
**Source package:** ```org.apache.ctakes.relationextractor.metastasis```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Products:** Identified Annotation, Location Relation  

No available configuration parameters.  

</details>


### Gold Annotation Copier
<details>
<summary>Copies an annotation type from the Gold view to the System view.</summary>

**Source class:** [```CopyFromGold```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/eval/CopyFromGold.java)  
**Source package:** ```org.apache.ctakes.relationextractor.eval```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|AnnotationClasses||Class[]|Yes||
|GoldViewName||String|Yes||

</details>


### Gold Stats Calculator
<details>
<summary>Count various stats such as token and relation counts based on the gold standard data.</summary>

**Source class:** [```GoldAnnotationStatsCalculator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/data/GoldAnnotationStatsCalculator.java)  
**Source package:** ```org.apache.ctakes.relationextractor.data```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Sentence, Base Token, Identified Annotation, Generic Relation, Location Relation, Degree Relation  

No available configuration parameters.  

</details>


### Identified Annotation Expander
<details>
<summary>Enlarges the text span of an identified annotation based upon part of speech.</summary>

**Source class:** [```IdentifiedAnnotationExpander```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/IdentifiedAnnotationExpander.java)  
**Source package:** ```org.apache.ctakes.relationextractor.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Identified Annotation  

No available configuration parameters.  

</details>


---
## Piper Files

### Default Relation Pipeline
<details>
<summary> Clinical Pipeline with degree-of and location-of relations.</summary>

[Default Relation Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/user/resources/org/apache/ctakes/relation/extractor/pipeline/DefaultRelationPipeline.piper)  

> $\textcolor{gray}{\textsf{// Clinical Pipeline with degree-of and location-of relations. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Default Clinical Pipeline }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [DefaultFastPipeline](ctakes-clinical-pipeline#Default-Fast-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// degree-of, relation-of }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [RelationSubPipe](ctakes-relation-extractor#Relation-Sub-Pipe)<br>
</details>


### Relation Sub Pipe
<details>
<summary> Commands and parameters to create a default relation extraction sub-pipeline.</summary>

[Relation Sub Pipe](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/user/resources/org/apache/ctakes/relation/extractor/pipeline/RelationSubPipe.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a default relation extraction sub-pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// This is not a full pipeline. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Modifiers. Use addLogged to log start and finish of processing.  There aren't default models, so set specifically }}$<br>
> $\textcolor{green}{\textbf{add}}$ [ModifierExtractorAnnotator](ctakes-relation-extractor#Modifier-Extractor) $\textcolor{purple}{\textbf{classifierJarPath}}$= $\textcolor{violet}{\textsf{/org/apache/ctakes/relation/extractor/models/modifier\\_extractor/model.jar}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Degree of severity, etc. }}$<br>
> $\textcolor{green}{\textbf{add}}$ [DegreeOfRelationExtractorAnnotator](ctakes-relation-extractor#Degree-of-Annotator) $\textcolor{purple}{\textbf{classifierJarPath}}$= $\textcolor{violet}{\textsf{/org/apache/ctakes/relation/extractor/models/degree\\_of/model.jar}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Location. }}$<br>
> $\textcolor{green}{\textbf{add}}$ [LocationOfRelationExtractorAnnotator](ctakes-relation-extractor#Location-of-Annotator) $\textcolor{purple}{\textbf{classifierJarPath}}$= $\textcolor{violet}{\textsf{/org/apache/ctakes/relation/extractor/models/location\\_of/model.jar}}$<br>
</details>


### Sectioned Relation Pipeline
<details>
<summary> Clinical Pipeline with section, paragraph and list detection and degree-of and location-of relations</summary>

[Sectioned Relation Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/user/resources/org/apache/ctakes/relation/extractor/pipeline/SectionedRelationPipeline.piper)  

> $\textcolor{gray}{\textsf{// Clinical Pipeline with section, paragraph and list detection and degree-of and location-of relations }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Default Clinical Pipeline with section, paragraph and list detection }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [SectionedFastPipeline](ctakes-clinical-pipeline#Sectioned-Fast-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// degree-of, relation-of }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [RelationSubPipe](ctakes-relation-extractor#Relation-Sub-Pipe)<br>
</details>


### Ts Default Relation Pipeline
<details>
<summary> Thread Safe Default Clinical Pipeline with degree-of and location-of relations</summary>

[Ts Default Relation Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/user/resources/org/apache/ctakes/relation/extractor/pipeline/TsDefaultRelationPipeline.piper)  

> $\textcolor{gray}{\textsf{// Thread Safe Default Clinical Pipeline with degree-of and location-of relations }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Default Clinical Pipeline }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsDefaultFastPipeline](ctakes-clinical-pipeline#Ts-Default-Fast-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// degree-of, relation-of }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsRelationSubPipe](ctakes-relation-extractor#Ts-Relation-Sub-Pipe)<br>
</details>


### Ts Relation Sub Pipe
<details>
<summary> Commands and parameters to create a relation extraction sub-pipeline.</summary>

[Ts Relation Sub Pipe](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/user/resources/org/apache/ctakes/relation/extractor/pipeline/TsRelationSubPipe.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a relation extraction sub-pipeline. }}$<br>
> $\textcolor{gray}{\textsf{//  This is not a full pipeline. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Modifiers. Use addLogged to log start and finish of processing.  There aren't default models, so set specifically }}$<br>
> $\textcolor{green}{\textbf{add}}$ $\textcolor{blue}{\textsf{concurrent.ThreadSafeModifierExtractor}}$ $\textcolor{purple}{\textbf{classifierJarPath}}$= $\textcolor{violet}{\textsf{/org/apache/ctakes/relation/extractor/models/modifier\\_extractor/model.jar}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Degree of severity, etc. }}$<br>
> $\textcolor{green}{\textbf{add}}$ $\textcolor{blue}{\textsf{concurrent.ThreadSafeDegreeExtractor}}$ $\textcolor{purple}{\textbf{classifierJarPath}}$= $\textcolor{violet}{\textsf{/org/apache/ctakes/relation/extractor/models/degree\\_of/model.jar}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Location. }}$<br>
> $\textcolor{green}{\textbf{add}}$ $\textcolor{blue}{\textsf{concurrent.ThreadSafeLocationExtractor}}$ $\textcolor{purple}{\textbf{classifierJarPath}}$= $\textcolor{violet}{\textsf{/org/apache/ctakes/relation/extractor/models/location\\_of/model.jar}}$<br>
</details>


### Ts Sectioned Relation Pipeline
<details>
<summary> Thread Safe Clinical Pipeline with section, paragraph and list detection and degree-of and location-of relations.</summary>

[Ts Sectioned Relation Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/user/resources/org/apache/ctakes/relation/extractor/pipeline/TsSectionedRelationPipeline.piper)  

> $\textcolor{gray}{\textsf{// Thread Safe Clinical Pipeline with section, paragraph and list detection and degree-of and location-of relations. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Default Clinical Pipeline with section, paragraph and list detection }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsSectionedFastPipeline](ctakes-clinical-pipeline#Ts-Sectioned-Fast-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// degree-of, relation-of }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsRelationSubPipe](ctakes-relation-extractor#Ts-Relation-Sub-Pipe)<br>
</details>


