
The assertion annotators provide a mechanism for examining and documenting the real-world implications for annotations in text.  
For example, one might assume that a mention of "diabetes" in text implies that patient has diabetes.
However, the assertion module will consider whether a named entity or event is negated, uncertain,
used in a generic way, or in the context of a person's history.
Additionally, the subject of the statement may be someone other than the patient
(e.g., the patient's father, for "father has hx of diabetes").
Each of these attributes illustrate how the "assertion" value of a named entity might be marked.  
The annotators set the value of their attribute using constants in
```org.apache.ctakes.typesystem.type.constants.CONST```


[Collection Readers](#Collection-Readers)  
[Annotation Engines](#Annotation-Engines)  
[Output Writers](#Output-Writers)  
[Utilities](#Utilities)  
[Piper Files](#Piper-Files)


---
## Collection Readers

### NegEx Corpus Reader
<details>
<summary>Reads lines from file named by AssertionConst.NEGEX_CORPUS</summary>

**Source class:** [```NegExCorpusReader```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/cr/NegExCorpusReader.java)  
**Source package:** ```org.apache.ctakes.assertion.cr```  
**Parent class:** ```org.apache.uima.collection.CollectionReader_ImplBase```  
**Products:** Document Id, Identified Annotation  

No available configuration parameters.  

</details>


### XMI Reader (4)
<details>
<summary>Reads document texts and annotations from XMI files specified in a provided list.</summary>

**Source class:** [```XMIReader```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/eval/XMIReader.java)  
**Source package:** ```org.apache.ctakes.assertion.eval```  
**Parent class:** ```org.apache.uima.fit.component.JCasCollectionReader_ImplBase```  
**Products:** Document Id  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|files|The XMI files to be loaded|List|Yes||

</details>


### XMI in Dir Reader (2)
<details>
<summary>Reads document texts and annotations from XMI files in a directory.</summary>

**Source class:** [```XmiCollectionReaderCtakes```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/cr/XmiCollectionReaderCtakes.java)  
**Source package:** ```org.apache.ctakes.assertion.cr```  
**Parent class:** ```org.apache.uima.collection.CollectionReader_ImplBase```  
**Products:** Document Id  

No available configuration parameters.  

</details>


---
## Annotation Engines

### Assertion Engine
<details>
<summary>Adds Negation, Uncertainty, Conditional and Subject to annotations.</summary>

**Source class:** [```AssertionAnalysisEngine```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/medfacts/AssertionAnalysisEngine.java)  
**Source package:** ```org.apache.ctakes.assertion.medfacts```  
**Parent class:** ```org.apache.uima.analysis_component.JCasAnnotator_ImplBase```  
**Dependencies:** Identified Annotation  

No available configuration parameters.  

</details>


### Assertion Engine (FIT)
<details>
<summary>Adds Negation, Uncertainty, Conditional and Subject to annotations.</summary>

**Source class:** [```AssertionAnalysisEngineFit```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/medfacts/AssertionAnalysisEngineFit.java)  
**Source package:** ```org.apache.ctakes.assertion.medfacts```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Identified Annotation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|assertionModelResource||String|Yes|org/apache/ctakes/assertion/models/ i2b2.model|
|cueModelResource||String|Yes|org/apache/ctakes/assertion/models/ cue.model|
|enabledFeaturesResource||String|Yes|org/apache/ctakes/assertion/models/ featureFile11b|
|posModelResource||String|Yes|org/apache/ctakes/assertion/models/ pos.model|
|scopeModelResource||String|Yes|org/apache/ctakes/assertion/models/ scope.model|

</details>


### ClearTK Conditional Annotator
<details>
<summary>Determines whether or not Identified Annotations are conditional.</summary>

**Source class:** [```ConditionalCleartkAnalysisEngine```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/medfacts/cleartk/ConditionalCleartkAnalysisEngine.java)  
**Source package:** ```org.apache.ctakes.assertion.medfacts.cleartk```  
**Parent class:** [```org.apache.ctakes.assertion.medfacts.cleartk.AssertionCleartkAnalysisEngine```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/medfacts/cleartk/AssertionCleartkAnalysisEngine.java)  
**Dependencies:** Identified Annotation  
**Usables:** Document Id  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|FEATURE_CONFIG|Feature configuration to use (for experiments)|FEATURE_CONFIG|No||
|FeatureSelectionURI|provides a URI where the feature selection data will be written|URI|No||
|GoldViewName|view containing the manual identified annotations (especially EntityMention and EventMention annotations); needed for training|String|No||
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|mapTrainFileToDomain|a map of filenames to their respective domains (i.e., directories that contain them)|String|No||
|PortionOfDataToUse|How much data to actually use during training (e.g. for building learning curves)|double|No||
|PrintErrors|Print errors true/false|boolean|No|false|
|ProbabilityOfKeepingADefaultExample|probability that a default example should be retained for training|double|No||
|WhetherToDoFeatureSelection|the Chi-squared threshold at which features should be removed|Float|No||

</details>


### ClearTK Conditional Annotator
<details>
<summary>Determines whether or not Identified Annotations are conditional.</summary>

**Source class:** [```ConditionalCleartkAnalysisEngineWindowed```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/medfacts/cleartk/windowed/ConditionalCleartkAnalysisEngineWindowed.java)  
**Source package:** ```org.apache.ctakes.assertion.medfacts.cleartk.windowed```  
**Parent class:** [```org.apache.ctakes.assertion.medfacts.cleartk.windowed.WindowedAssertionCleartkAnalysisEngine```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/medfacts/cleartk/windowed/WindowedAssertionCleartkAnalysisEngine.java)  
**Dependencies:** Identified Annotation  
**Usables:** Document Id  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|FEATURE_CONFIG|Feature configuration to use (for experiments)|FEATURE_CONFIG|No||
|FeatureSelectionURI|provides a URI where the feature selection data will be written|URI|No||
|GoldViewName|view containing the manual identified annotations (especially EntityMention and EventMention annotations); needed for training|String|No||
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|mapTrainFileToDomain|a map of filenames to their respective domains (i.e., directories that contain them)|String|No||
|PortionOfDataToUse|How much data to actually use during training (e.g. for building learning curves)|double|No||
|PrintErrors|Print errors true/false|boolean|No|false|
|ProbabilityOfKeepingADefaultExample|probability that a default example should be retained for training|double|No||
|WhetherToDoFeatureSelection|the Chi-squared threshold at which features should be removed|Float|No||

</details>


### Concept Converter
<details>
<summary>Creates a simple Concept for each Identified Annotation.</summary>

**Source class:** [```ConceptConverterAnalysisEngine```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/medfacts/ConceptConverterAnalysisEngine.java)  
**Source package:** ```org.apache.ctakes.assertion.medfacts```  
**Parent class:** ```org.apache.uima.analysis_component.JCasAnnotator_ImplBase```  
**Dependencies:** Identified Annotation  

No available configuration parameters.  

</details>


### Generic Status Annotator
<details>
<summary>Annotates the Generic status for Identified Annotations.</summary>

**Source class:** [```GenericAttributeAnalysisEngine```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/attributes/GenericAttributeAnalysisEngine.java)  
**Source package:** ```org.apache.ctakes.assertion.attributes```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Sentence, Identified Annotation  

No available configuration parameters.  

</details>


### Generic Status ClearTK Annotator
<details>
<summary>Annotates the Generic status for Identified Annotations.</summary>

**Source class:** [```GenericCleartkAnalysisEngine```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/medfacts/cleartk/GenericCleartkAnalysisEngine.java)  
**Source package:** ```org.apache.ctakes.assertion.medfacts.cleartk```  
**Parent class:** [```org.apache.ctakes.assertion.medfacts.cleartk.AssertionCleartkAnalysisEngine```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/medfacts/cleartk/AssertionCleartkAnalysisEngine.java)  
**Dependencies:** Sentence, Identified Annotation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|FEATURE_CONFIG|Feature configuration to use (for experiments)|FEATURE_CONFIG|No||
|FeatureSelectionURI|provides a URI where the feature selection data will be written|URI|No||
|GoldViewName|view containing the manual identified annotations (especially EntityMention and EventMention annotations); needed for training|String|No||
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|mapTrainFileToDomain|a map of filenames to their respective domains (i.e., directories that contain them)|String|No||
|PortionOfDataToUse|How much data to actually use during training (e.g. for building learning curves)|double|No||
|PrintErrors|Print errors true/false|boolean|No|false|
|ProbabilityOfKeepingADefaultExample|probability that a default example should be retained for training|double|No||
|WhetherToDoFeatureSelection|the Chi-squared threshold at which features should be removed|Float|No||

</details>


### Generic Status ClearTK Annotator
<details>
<summary>Annotates the Generic status for Identified Annotations.</summary>

**Source class:** [```GenericCleartkAnalysisEngineWindowed```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/medfacts/cleartk/windowed/GenericCleartkAnalysisEngineWindowed.java)  
**Source package:** ```org.apache.ctakes.assertion.medfacts.cleartk.windowed```  
**Parent class:** [```org.apache.ctakes.assertion.medfacts.cleartk.windowed.WindowedAssertionCleartkAnalysisEngine```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/medfacts/cleartk/windowed/WindowedAssertionCleartkAnalysisEngine.java)  
**Dependencies:** Sentence, Identified Annotation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|FEATURE_CONFIG|Feature configuration to use (for experiments)|FEATURE_CONFIG|No||
|FeatureSelectionURI|provides a URI where the feature selection data will be written|URI|No||
|GoldViewName|view containing the manual identified annotations (especially EntityMention and EventMention annotations); needed for training|String|No||
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|mapTrainFileToDomain|a map of filenames to their respective domains (i.e., directories that contain them)|String|No||
|PortionOfDataToUse|How much data to actually use during training (e.g. for building learning curves)|double|No||
|PrintErrors|Print errors true/false|boolean|No|false|
|ProbabilityOfKeepingADefaultExample|probability that a default example should be retained for training|double|No||
|WhetherToDoFeatureSelection|the Chi-squared threshold at which features should be removed|Float|No||

</details>


### History of ClearTK Annotator
<details>
<summary>Annotate History of property.</summary>

**Source class:** [```HistoryCleartkAnalysisEngine```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/medfacts/cleartk/HistoryCleartkAnalysisEngine.java)  
**Source package:** ```org.apache.ctakes.assertion.medfacts.cleartk```  
**Parent class:** [```org.apache.ctakes.assertion.medfacts.cleartk.AssertionCleartkAnalysisEngine```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/medfacts/cleartk/AssertionCleartkAnalysisEngine.java)  
**Dependencies:** Sentence, Identified Annotation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|FEATURE_CONFIG|Feature configuration to use (for experiments)|FEATURE_CONFIG|No||
|FeatureSelectionURI|provides a URI where the feature selection data will be written|URI|No||
|GoldViewName|view containing the manual identified annotations (especially EntityMention and EventMention annotations); needed for training|String|No||
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|mapTrainFileToDomain|a map of filenames to their respective domains (i.e., directories that contain them)|String|No||
|PortionOfDataToUse|How much data to actually use during training (e.g. for building learning curves)|double|No||
|PrintErrors|Print errors true/false|boolean|No|false|
|ProbabilityOfKeepingADefaultExample|probability that a default example should be retained for training|double|No||
|WhetherToDoFeatureSelection|the Chi-squared threshold at which features should be removed|Float|No||

</details>


### History of ClearTK Annotator
<details>
<summary>Annotate History of property.</summary>

**Source class:** [```HistoryCleartkAnalysisEngineWindowed```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/medfacts/cleartk/windowed/HistoryCleartkAnalysisEngineWindowed.java)  
**Source package:** ```org.apache.ctakes.assertion.medfacts.cleartk.windowed```  
**Parent class:** [```org.apache.ctakes.assertion.medfacts.cleartk.windowed.WindowedAssertionCleartkAnalysisEngine```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/medfacts/cleartk/windowed/WindowedAssertionCleartkAnalysisEngine.java)  
**Dependencies:** Sentence, Identified Annotation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|FEATURE_CONFIG|Feature configuration to use (for experiments)|FEATURE_CONFIG|No||
|FeatureSelectionURI|provides a URI where the feature selection data will be written|URI|No||
|GoldViewName|view containing the manual identified annotations (especially EntityMention and EventMention annotations); needed for training|String|No||
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|mapTrainFileToDomain|a map of filenames to their respective domains (i.e., directories that contain them)|String|No||
|PortionOfDataToUse|How much data to actually use during training (e.g. for building learning curves)|double|No||
|PrintErrors|Print errors true/false|boolean|No|false|
|ProbabilityOfKeepingADefaultExample|probability that a default example should be retained for training|double|No||
|WhetherToDoFeatureSelection|the Chi-squared threshold at which features should be removed|Float|No||

</details>


### Negation Annotator (ClearTK)
<details>
<summary>Annotates negation property.</summary>

**Source class:** [```PolarityCleartkAnalysisEngine```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/medfacts/cleartk/PolarityCleartkAnalysisEngine.java)  
**Source package:** ```org.apache.ctakes.assertion.medfacts.cleartk```  
**Parent class:** [```org.apache.ctakes.assertion.medfacts.cleartk.AssertionCleartkAnalysisEngine```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/medfacts/cleartk/AssertionCleartkAnalysisEngine.java)  
**Dependencies:** Sentence, Identified Annotation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|FEATURE_CONFIG|Feature configuration to use (for experiments)|FEATURE_CONFIG|No||
|FeatureSelectionURI|provides a URI where the feature selection data will be written|URI|No||
|GoldViewName|view containing the manual identified annotations (especially EntityMention and EventMention annotations); needed for training|String|No||
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|mapTrainFileToDomain|a map of filenames to their respective domains (i.e., directories that contain them)|String|No||
|PortionOfDataToUse|How much data to actually use during training (e.g. for building learning curves)|double|No||
|PrintErrors|Print errors true/false|boolean|No|false|
|ProbabilityOfKeepingADefaultExample|probability that a default example should be retained for training|double|No||
|WhetherToDoFeatureSelection|the Chi-squared threshold at which features should be removed|Float|No||

</details>


### Negation Annotator (ClearTK)
<details>
<summary>Annotates negation property.</summary>

**Source class:** [```PolarityCleartkAnalysisEngineWindowed```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/medfacts/cleartk/windowed/PolarityCleartkAnalysisEngineWindowed.java)  
**Source package:** ```org.apache.ctakes.assertion.medfacts.cleartk.windowed```  
**Parent class:** [```org.apache.ctakes.assertion.medfacts.cleartk.windowed.WindowedAssertionCleartkAnalysisEngine```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/medfacts/cleartk/windowed/WindowedAssertionCleartkAnalysisEngine.java)  
**Dependencies:** Sentence, Identified Annotation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|FEATURE_CONFIG|Feature configuration to use (for experiments)|FEATURE_CONFIG|No||
|FeatureSelectionURI|provides a URI where the feature selection data will be written|URI|No||
|GoldViewName|view containing the manual identified annotations (especially EntityMention and EventMention annotations); needed for training|String|No||
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|mapTrainFileToDomain|a map of filenames to their respective domains (i.e., directories that contain them)|String|No||
|PortionOfDataToUse|How much data to actually use during training (e.g. for building learning curves)|double|No||
|PrintErrors|Print errors true/false|boolean|No|false|
|ProbabilityOfKeepingADefaultExample|probability that a default example should be retained for training|double|No||
|WhetherToDoFeatureSelection|the Chi-squared threshold at which features should be removed|Float|No||

</details>


### Negation Annotator (Feda)
<details>
<summary>Annotates negation property.</summary>

**Source class:** [```PolarityFedaCleartkAnalysisEngine```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/medfacts/cleartk/PolarityFedaCleartkAnalysisEngine.java)  
**Source package:** ```org.apache.ctakes.assertion.medfacts.cleartk```  
**Parent class:** [```org.apache.ctakes.assertion.medfacts.cleartk.PolarityCleartkAnalysisEngine```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/medfacts/cleartk/PolarityCleartkAnalysisEngine.java)  
**Dependencies:** Sentence, Identified Annotation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|FEATURE_CONFIG|Feature configuration to use (for experiments)|FEATURE_CONFIG|No||
|FeatureSelectionURI|provides a URI where the feature selection data will be written|URI|No||
|GoldViewName|view containing the manual identified annotations (especially EntityMention and EventMention annotations); needed for training|String|No||
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|mapTrainFileToDomain|a map of filenames to their respective domains (i.e., directories that contain them)|String|No||
|PortionOfDataToUse|How much data to actually use during training (e.g. for building learning curves)|double|No||
|PrintErrors|Print errors true/false|boolean|No|false|
|ProbabilityOfKeepingADefaultExample|probability that a default example should be retained for training|double|No||
|WhetherToDoFeatureSelection|the Chi-squared threshold at which features should be removed|Float|No||

</details>


### Property Cue Finder
<details>
<summary>Reads assertion cue words from file and annotates them.</summary>

**Source class:** [```AlternateCuePhraseAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/medfacts/cleartk/AlternateCuePhraseAnnotator.java)  
**Source package:** ```org.apache.ctakes.assertion.medfacts.cleartk```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Base Token  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|INPUT_FILE|Directory containing cue phrase files|String|No||

</details>


---
## Output Writers

### Judged Attribute XMI Writer
<details>
<summary>Writes XMI File based upon judged attributes.</summary>

**Source class:** [```JudgeAttributeInstances```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/cc/JudgeAttributeInstances.java)  
**Source package:** ```org.apache.ctakes.assertion.cc```  
**Parent class:** ```org.apache.uima.fit.component.JCasConsumer_ImplBase```  
**Dependencies:** Identified Annotation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|outputDirectoryName|takes a path to directory into which output files will be written.|String|Yes||
|xmlSchemeName|specifies the UIMA XML serialization scheme that should be used. Valid values for this parameter are 'XMI' (default) and 'XCAS'.|String|Yes|XMI|

</details>


---
## Utilities

### Gold View Merger
<details>
<summary>Read in gold annotations from XMI and create a view within the current CAS, and copy the gold annotations into the new view within the current CAS.</summary>

**Source class:** [```MergeGoldViewFromOneCasIntoInitialViewOfAnotherCas```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/eval/MergeGoldViewFromOneCasIntoInitialViewOfAnotherCas.java)  
**Source package:** ```org.apache.ctakes.assertion.eval```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Document Id  
**Products:** Identified Annotation  

No available configuration parameters.  

</details>


### I2B2 Challenge Reader
<details>
<summary>Reads entities and their properties from file. </summary>

**Source class:** [```I2B2Challenge2010CollectionReader```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/cr/I2B2Challenge2010CollectionReader.java)  
**Source package:** ```org.apache.ctakes.assertion.cr```  
**Parent class:** ```org.apache.uima.collection.CollectionReader_ImplBase```  
**Products:** Document Id, Identified Annotation  

No available configuration parameters.  

</details>


### Knowtator XML Reader (Generic)
<details>
<summary>Read named entity annotations from knowtator xml files into the CAS.</summary>

**Source class:** [```GoldEntityAndAttributeReader```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/cr/GoldEntityAndAttributeReader.java)  
**Source package:** ```org.apache.ctakes.assertion.cr```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Products:** Identified Annotation, Generic Relation  

No available configuration parameters.  

</details>


### Knowtator XML Reader (MiPACQ)
<details>
<summary>Reads annotations from MiPACQ schema Knowtator XML files in a directory.</summary>

**Source class:** [```MiPACQKnowtatorXMLReader```](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/main/java/org/apache/ctakes/assertion/cr/MiPACQKnowtatorXMLReader.java)  
**Source package:** ```org.apache.ctakes.assertion.cr```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Products:** Identified Annotation, Generic Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|TextDirectory|directory containing the text files (if DocumentIDs are just filenames); defaults to assuming that DocumentIDs are full file paths|File|Yes||
|SetDefaults|whether or not to set default attribute values if no annotation is present|boolean|No||

</details>


---
## Piper Files

### Assertion Sub Pipe
<details>
<summary> Commands and parameters to create a default entity attributes processing sub-pipeline.</summary>

[Assertion Sub Pipe](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/user/resources/org/apache/ctakes/assertion/pipeline/AssertionSubPipe.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a default entity attributes processing sub-pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// This is not a full pipeline. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add the Dependency parser for use by assertion }}$<br>
> $\textcolor{green}{\textbf{addDescription}}$ [ClearNLPDependencyParserAE](ctakes-dependency-parser#ClearNLP-Dependency-Parser)<br>
> $\textcolor{gray}{\textsf{// Add the Semantic Role Labeler parser for use by assertion }}$<br>
> $\textcolor{green}{\textbf{add}}$ [ClearNLPSemanticRoleLabelerAE](ctakes-dependency-parser#ClearNLP-Semantic-Role-Labeler)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add the assertion packages for class lookups }}$<br>
> $\textcolor{orange}{\textbf{package}}$ $\textcolor{blue}{\textsf{org.apache.ctakes.assertion.medfacts}}$<br>
> $\textcolor{orange}{\textbf{package}}$ $\textcolor{blue}{\textsf{org.apache.ctakes.assertion.attributes}}$<br>
> $\textcolor{green}{\textbf{add}}$ [ConceptConverterAnalysisEngine](ctakes-assertion#Concept-Converter)<br>
> $\textcolor{green}{\textbf{add}}$ [AssertionAnalysisEngineFit](ctakes-assertion#Assertion-Engine-(FIT))<br>
> $\textcolor{green}{\textbf{add}}$ [GenericAttributeAnalysisEngine](ctakes-assertion#Generic-Status-Annotator)<br>
> $\textcolor{green}{\textbf{add}}$ $\textcolor{blue}{\textsf{SubjectAttributeAnalysisEngine}}$<br>
</details>


### Attribute Cleartk Sub Pipe
<details>
<summary> Commands and parameters to create a default entity attributes processing sub-pipeline.</summary>

[Attribute Cleartk Sub Pipe](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/user/resources/org/apache/ctakes/assertion/pipeline/AttributeCleartkSubPipe.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a default entity attributes processing sub-pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// This is not a full pipeline. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add the Dependency parser for use by SubjectCleartkAnalysisEngine. }}$<br>
> $\textcolor{gray}{\textsf{//   If you remove the Subject annotator you might be able to remove the dependency parser. }}$<br>
> $\textcolor{green}{\textbf{addDescription}}$ [ClearNLPDependencyParserAE](ctakes-dependency-parser#ClearNLP-Dependency-Parser)<br>
> $\textcolor{gray}{\textsf{// Add the Semantic Role Labeler parser for use by cleartk. }}$<br>
> $\textcolor{gray}{\textsf{// Not necessary for assertion anymore, but it is used for temporal, coref, and others so be careful removing this. }}$<br>
> $\textcolor{green}{\textbf{add}}$ [ClearNLPSemanticRoleLabelerAE](ctakes-dependency-parser#ClearNLP-Semantic-Role-Labeler)<br>
> <br>
> $\textcolor{green}{\textbf{addDescription}}$ [PolarityCleartkAnalysisEngine](ctakes-assertion#Negation-Annotator-(ClearTK))<br>
> $\textcolor{green}{\textbf{addDescription}}$ $\textcolor{blue}{\textsf{UncertaintyCleartkAnalysisEngine}}$<br>
> $\textcolor{green}{\textbf{addDescription}}$ [HistoryCleartkAnalysisEngine](ctakes-assertion#History-of-ClearTK-Annotator)<br>
> $\textcolor{green}{\textbf{addDescription}}$ [ConditionalCleartkAnalysisEngine](ctakes-assertion#ClearTK-Conditional-Annotator)<br>
> $\textcolor{green}{\textbf{addDescription}}$ [GenericCleartkAnalysisEngine](ctakes-assertion#Generic-Status-ClearTK-Annotator)<br>
> $\textcolor{green}{\textbf{addDescription}}$ $\textcolor{blue}{\textsf{SubjectCleartkAnalysisEngine}}$<br>
</details>


### Ts Attribute Cleartk Sub Pipe
<details>
<summary> Commands and parameters to create a thread-safe default entity attributes processing sub-pipeline.</summary>

[Ts Attribute Cleartk Sub Pipe](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/user/resources/org/apache/ctakes/assertion/pipeline/TsAttributeCleartkSubPipe.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a thread-safe default entity attributes processing sub-pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// This is not a full pipeline. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add the Dependency parser for use by cleartk }}$<br>
> $\textcolor{green}{\textbf{addDescription}}$ $\textcolor{blue}{\textsf{concurrent.ThreadSafeClearNlpDepParser}}$<br>
> $\textcolor{gray}{\textsf{// Add the Semantic Role Labeler parser for use by cleartk }}$<br>
> $\textcolor{green}{\textbf{addDescription}}$ $\textcolor{blue}{\textsf{concurrent.ThreadSafeClearNlpSemRoleLabeler}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add the cleartk package for cleartk class lookups }}$<br>
> $\textcolor{orange}{\textbf{package}}$ $\textcolor{blue}{\textsf{org.apache.ctakes.assertion.medfacts.cleartk}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add the cleartk attribute engines, logging for them as a block }}$<br>
> $\textcolor{green}{\textbf{add}}$ [StartFinishLogger](../core/ctakes-core.md#Start-or-Finish-Logger) $\textcolor{purple}{\textbf{LOGGER\\_NAME}}$= $\textcolor{violet}{\textsf{CleartkAnalysisEngine}}$ $\textcolor{purple}{\textbf{LOGGER\\_TASK}}$= $\textcolor{violet}{\textsf{"Assigning Attributes"}}$<br>
> $\textcolor{green}{\textbf{addDescription}}$ [PolarityCleartkAnalysisEngine](ctakes-assertion#Negation-Annotator-(ClearTK))<br>
> $\textcolor{green}{\textbf{addDescription}}$ $\textcolor{blue}{\textsf{UncertaintyCleartkAnalysisEngine}}$<br>
> $\textcolor{green}{\textbf{addDescription}}$ [HistoryCleartkAnalysisEngine](ctakes-assertion#History-of-ClearTK-Annotator)<br>
> $\textcolor{green}{\textbf{addDescription}}$ [ConditionalCleartkAnalysisEngine](ctakes-assertion#ClearTK-Conditional-Annotator)<br>
> $\textcolor{green}{\textbf{addDescription}}$ [GenericCleartkAnalysisEngine](ctakes-assertion#Generic-Status-ClearTK-Annotator)<br>
> $\textcolor{green}{\textbf{addDescription}}$ $\textcolor{blue}{\textsf{SubjectCleartkAnalysisEngine}}$<br>
> $\textcolor{green}{\textbf{add}}$ [StartFinishLogger](../core/ctakes-core.md#Start-or-Finish-Logger) $\textcolor{purple}{\textbf{LOGGER\\_NAME}}$= $\textcolor{violet}{\textsf{CleartkAnalysisEngine}}$ $\textcolor{purple}{\textbf{LOGGER\\_TASK}}$= $\textcolor{violet}{\textsf{"Assigning Attributes"}}$<br>
</details>


### Windowed Attribute Cleartk Sub Pipe
<details>
<summary> Commands and parameters to create a default entity attributes processing sub-pipeline for large files.  This is not a full pipeline.</summary>

[Windowed Attribute Cleartk Sub Pipe](https://github.com/apache/ctakes/blob/main/ctakes-assertion/src/user/resources/org/apache/ctakes/assertion/pipeline/WindowedAttributeCleartkSubPipe.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a default entity attributes processing sub-pipeline for large files.  This is not a full pipeline. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add the Dependency parser for use by cleartk }}$<br>
> $\textcolor{green}{\textbf{addDescription}}$ [ClearNLPDependencyParserAE](ctakes-dependency-parser#ClearNLP-Dependency-Parser)<br>
> $\textcolor{gray}{\textsf{// Add the Semantic Role Labeler parser for use by cleartk }}$<br>
> $\textcolor{green}{\textbf{add}}$ [ClearNLPSemanticRoleLabelerAE](ctakes-dependency-parser#ClearNLP-Semantic-Role-Labeler)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add the cleartk package for cleartk class lookups }}$<br>
> $\textcolor{orange}{\textbf{package}}$ $\textcolor{blue}{\textsf{org.apache.ctakes.assertion.medfacts.cleartk}}$<br>
> $\textcolor{orange}{\textbf{package}}$ $\textcolor{blue}{\textsf{org.apache.ctakes.assertion.medfacts.cleartk.windowed}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Add the cleartk attribute engines, logging for them as a block }}$<br>
> $\textcolor{green}{\textbf{add}}$ [StartFinishLogger](../core/ctakes-core.md#Start-or-Finish-Logger) $\textcolor{purple}{\textbf{LOGGER\\_NAME}}$= $\textcolor{violet}{\textsf{CleartkAnalysisEngine}}$ $\textcolor{purple}{\textbf{LOGGER\\_TASK}}$= $\textcolor{violet}{\textsf{"Assigning Attributes"}}$<br>
> $\textcolor{green}{\textbf{addDescription}}$ [PolarityCleartkAnalysisEngineWindowed](ctakes-assertion#Negation-Annotator-(ClearTK))<br>
> $\textcolor{green}{\textbf{addDescription}}$ $\textcolor{blue}{\textsf{UncertaintyCleartkAnalysisEngineWindowed}}$<br>
> $\textcolor{green}{\textbf{addDescription}}$ [HistoryCleartkAnalysisEngineWindowed](ctakes-assertion#History-of-ClearTK-Annotator)<br>
> $\textcolor{green}{\textbf{addDescription}}$ [ConditionalCleartkAnalysisEngineWindowed](ctakes-assertion#ClearTK-Conditional-Annotator)<br>
> $\textcolor{green}{\textbf{addDescription}}$ [GenericCleartkAnalysisEngineWindowed](ctakes-assertion#Generic-Status-ClearTK-Annotator)<br>
> $\textcolor{green}{\textbf{addDescription}}$ $\textcolor{blue}{\textsf{SubjectCleartkAnalysisEngineWindowed}}$<br>
> $\textcolor{green}{\textbf{add}}$ [StartFinishLogger](../core/ctakes-core.md#Start-or-Finish-Logger) $\textcolor{purple}{\textbf{LOGGER\\_NAME}}$= $\textcolor{violet}{\textsf{CleartkAnalysisEngine}}$ $\textcolor{purple}{\textbf{LOGGER\\_TASK}}$= $\textcolor{violet}{\textsf{"Assigning Attributes"}}$<br>
</details>


