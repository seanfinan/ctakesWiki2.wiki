
Contains code and resources required by all or most other cTAKES modules.

Some of the primary functionality covered in ctakes-core and useful to beginners:
* Read files from disk: [FileTreeReader](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cr/FileTreeReader.java)
* Find sections in a document: [SimpleSegmentAnnotator](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/SimpleSegmentAnnotator.java), [BsvRegexSectionizer](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/BsvRegexSectionizer.java)
* Find lists in a document: [ListAnnotator](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/ListAnnotator.java)
* Find paragraphs in a document: [ParagraphAnnotator](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/ParagraphAnnotator.java)
* Find sentences in a document: [SentenceDetector](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/SentenceDetector.java), [SentenceDetectorAnnotatorBIO](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/SentenceDetectorAnnotatorBIO.java)
* Find tokens in a document: [TokenizerAnnotator](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/TokenizerAnnotator.java), [TokenizerAnnotatorPTB](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/TokenizerAnnotatorPTB.java)
* Run Python scripts: [PythonRunner](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/PythonRunner.java)
* Pip a Python project: [PythonPipper](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/PythonPipper.java)
* Write HTML-marked document: [HtmlTextWriter](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/html/HtmlTextWriter.java), [HtmlTextWriter](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/pretty/html/HtmlTextWriter.java)
* Write plain-marked document: [PrettyTextWriterFit](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/pretty/plaintext/PrettyTextWriterFit.java)
* Write all information to XML: [FileTreeXmiWriter](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/FileTreeXmiWriter.java)
* Write annotation information to a table: [SemanticTableFileWriter](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/SemanticTableFileWriter.java)
* Read and run piper files: [PiperFileReader](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/pipeline/PiperFileReader.java), [PiperFileRunner](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/pipeline/PiperFileRunner.java)
* Build pipelines from code: [PipelineBuilder](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/pipeline/PipelineBuilder.java)
* Find, create, inspect annotations: [util/annotation/](https://github.com/apache/ctakes/tree/main/ctakes-core/src/main/java/org/apache/ctakes/core/util/annotation)
* Create, inspect basic document information: [util/doc/](https://github.com/apache/ctakes/tree/main/ctakes-core/src/main/java/org/apache/ctakes/core/util/doc)
* Create, inspect basic time annotations: [CalendarUtil](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/util/CalendarUtil.java)

ctakes-core also contains two piper files that perform basic functions that are frequently used at the beginning of pipelines.
* [DefaultTokenizerPipeline.piper](https://github.com/apache/ctakes/blob/main/ctakes-core/src/user/resources/org/apache/ctakes/core/pipeline/DefaultTokenizerPipeline.piper)
* [FullTokenizerPipeline.piper](https://github.com/apache/ctakes/blob/main/ctakes-core/src/user/resources/org/apache/ctakes/core/pipeline/FullTokenizerPipeline.piper)

There are many more utility classes and resources in ctakes-core that are useful to cTAKES developers.

> 
[Collection Readers](#Collection-Readers)  
[Annotation Engines](#Annotation-Engines)  
[Output Writers](#Output-Writers)  
[Utilities](#Utilities)  
[Piper Files](#Piper-Files)


---
## Collection Readers

### File Tree Reader
<details>
<summary>Reads document texts from text files in a directory tree.</summary>

**Source class:** [```FileTreeReader```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cr/FileTreeReader.java)  
**Source package:** ```org.apache.ctakes.core.cr```  
**Parent class:** [```org.apache.ctakes.core.cr.AbstractFileTreeReader```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cr/AbstractFileTreeReader.java)  
**Products:** Document Id, Document Id Prefix  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|InputDirectory|Directory for all input files.|String|Yes||
|CRtoSpace|Change windows-format CR + LF character sequences to LF + <Space>.|boolean|No||
|Encoding|The character encoding used by the input files.|String|No||
|Extensions|The extensions of the files that the collection reader will read.|String[]|No|*|
|KeepCR|Keep windows-format carriage return characters at line endings.  This will only keep existing characters, it will not add them.|boolean|No||
|PatientLevel|The level in the directory hierarchy at which patient identifiers exist.Default value is 1; directly under root input directory.|int|No||
|StripQuotes|Replace document-enclosing quote characters with space characters.|boolean|No||
|WriteBanner|Write a large banner at each major step of the pipeline.|String|No|no|

</details>


### Files in Dir Cycle Reader
<details>
<summary>Reads document texts from text files in a directory, repeating for a number of iterations.</summary>

**Source class:** [```FilesInDirectoryCollectionCyclicalReads```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cr/FilesInDirectoryCollectionCyclicalReads.java)  
**Source package:** ```org.apache.ctakes.core.cr```  
**Parent class:** [```org.apache.ctakes.core.cr.FilesInDirectoryCollectionReader```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cr/FilesInDirectoryCollectionReader.java)  
**Products:** Document Id  

No available configuration parameters.  

</details>


### Files in Dir Reader
<details>
<summary>Reads document texts from text files in a directory.</summary>

**Source class:** [```FilesInDirectoryCollectionReader```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cr/FilesInDirectoryCollectionReader.java)  
**Source package:** ```org.apache.ctakes.core.cr```  
**Parent class:** ```org.apache.uima.collection.CollectionReader_ImplBase```  
**Products:** Document Id  

No available configuration parameters.  

</details>


### JDBC Note Table Reader
<details>
<summary>Reads document texts from database table's fields.</summary>

**Source class:** [```JdbcNotesReader```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cr/jdbc/JdbcNotesReader.java)  
**Source package:** ```org.apache.ctakes.core.cr.jdbc```  
**Parent class:** ```org.apache.uima.fit.component.JCasCollectionReader_ImplBase```  
**Products:** Document Id  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|DbDriver|JDBC driver ClassName.|String|Yes||
|DbPass|Password for database authentication.|String|Yes||
|DbUrl|JDBC URL that specifies database network location and name.|String|Yes||
|DbUser|Username for database authentication.|String|Yes||
|DocColumn|Name of column that contains the document text.|String|Yes||
|SqlStatement|SQL statement to retrieve the document.|String|Yes||
|BirthColumn|Name of column that contains the patient birth date.|String|No||
|DateColumn|Name of column that contains the document original date.|String|No||
|DbDecryptor|JDBC decryptor ClassName.|String|No||
|DeathColumn|Name of column that contains the patient death date.|String|No||
|DecryptPass|Password for text decryption.|String|No||
|EncounterIdColumn|Name of column that contains the encounter id.|String|No||
|FirstNameColumn|Name of column that contains the patient first name.|String|No||
|FirstSoundexColumn|Name of column that contains the patient first name soundex.|String|No||
|GenderColumn|Name of column that contains the patient gender.|String|No||
|IdColumns|Specifies column names that will be used to form a document ID.|String[]|No||
|IdDelimiter|Specifies delimiter used when document ID is built.|String|No||
|InstanceIdColumn|Name of column that contains the document instance id.|String|No||
|InstituteColumn|Name of column that contains the source institution.|String|No||
|KeepAlive|Flag that determines whether to keep JDBC connection open no matter what.|String|No||
|LastNameColumn|Name of column that contains the patient last name.|String|No||
|LastSoundexColumn|Name of column that contains the patient last name soundex.|String|No||
|MiddleNameColumn|Name of column that contains the patient middle name.|String|No||
|NoteSubtypeColumn|Name of column that contains the note subtype.|String|No||
|NoteTypeColumn|Name of column that contains the note type.|String|No||
|PatientColumn|Name of column that contains the patient identifier.|String|No||
|PatientIdColumn|Name of column that contains the patient id.|String|No||
|RevisionColumn|Name of column that contains the document revision number.|String|No||
|RevisionDateColumn|Name of column that contains the document revision date.|String|No||
|SpecialtyColumn|Name of column that contains the author specialty.|String|No||
|StandardColumn|Name of column that contains the document standard.|String|No||

</details>


### JDBC Reader
<details>
<summary>Reads document texts from database text fields.</summary>

**Source class:** [```JdbcCollectionReader```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cr/JdbcCollectionReader.java)  
**Source package:** ```org.apache.ctakes.core.cr```  
**Parent class:** ```org.apache.uima.fit.component.JCasCollectionReader_ImplBase```  
**Products:** Document Id  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|DbConnResrcName|Name of external resource for database connection.|String|Yes||
|DocTextColName|Name of column from resultset that contains the document text.|String|Yes||
|SqlStatement|SQL statement to retrieve the document.|String|Yes||
|DocIdColNames|Specifies column names that will be used to form a document ID.|String[]|No||
|DocIdDelimiter|Specifies delimiter used when document ID is built.|String|No||
|ValueFileResrcName|Name of external resource for prepared statement value file.|String|No||

</details>


### Lines in File Reader
<details>
<summary>Reads a document texts from a single text file, treating each line as a document.</summary>

**Source class:** [```LinesFromFileCollectionReader```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cr/LinesFromFileCollectionReader.java)  
**Source package:** ```org.apache.ctakes.core.cr```  
**Parent class:** ```org.apache.uima.collection.CollectionReader_ImplBase```  
**Products:** Document Id  

No available configuration parameters.  

</details>


### Lucene Field Reader
<details>
<summary>Reads document texts from Lucene text fields.</summary>

**Source class:** [```LuceneCollectionReader```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cr/LuceneCollectionReader.java)  
**Source package:** ```org.apache.ctakes.core.cr```  
**Parent class:** ```org.apache.uima.fit.component.CasCollectionReader_ImplBase```  
**Products:** Document Id  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|IndexDirectory|Location of lucene index|String|Yes||
|FieldName|Field to look in for document text|String|No||
|MaxWords|Maximum number of words to process (approximate -- actually based on characters)|int|No||

</details>


### Text Files Reader
<details>
<summary>Reads document texts from text files specified in a provided list.</summary>

**Source class:** [```TextReader```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cr/TextReader.java)  
**Source package:** ```org.apache.ctakes.core.cr```  
**Parent class:** ```org.apache.uima.fit.component.JCasCollectionReader_ImplBase```  
**Products:** Document Id  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|files|The text files to be loaded|List|Yes||

</details>


### XMI Reader (1)
<details>
<summary>Reads document texts and annotations from XMI files specified in a provided list.</summary>

**Source class:** [```XMIReader```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cr/XMIReader.java)  
**Source package:** ```org.apache.ctakes.core.cr```  
**Parent class:** ```org.apache.uima.fit.component.JCasCollectionReader_ImplBase```  
**Products:** Document Id  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|files|The XMI files to be loaded|List|Yes||

</details>


### XMI Tree Reader
<details>
<summary>Reads document texts and annotations from XMI files in a directory tree.</summary>

**Source class:** [```XmiTreeReader```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cr/XmiTreeReader.java)  
**Source package:** ```org.apache.ctakes.core.cr```  
**Parent class:** [```org.apache.ctakes.core.cr.AbstractFileTreeReader```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cr/AbstractFileTreeReader.java)  
**Products:** Document Id  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|InputDirectory|Directory for all input files.|String|Yes||
|CRtoSpace|Change windows-format CR + LF character sequences to LF + <Space>.|boolean|No||
|Encoding|The character encoding used by the input files.|String|No||
|Extensions|The extensions of the files that the collection reader will read.|String[]|No|*|
|KeepCR|Keep windows-format carriage return characters at line endings.  This will only keep existing characters, it will not add them.|boolean|No||
|PatientLevel|The level in the directory hierarchy at which patient identifiers exist.Default value is 1; directly under root input directory.|int|No||
|StripQuotes|Replace document-enclosing quote characters with space characters.|boolean|No||
|WriteBanner|Write a large banner at each major step of the pipeline.|String|No|no|

</details>


### XMI in Dir Reader (1)
<details>
<summary>Reads document texts and annotations from XMI files in a directory.</summary>

**Source class:** [```XmiCollectionReaderCtakes```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cr/XmiCollectionReaderCtakes.java)  
**Source package:** ```org.apache.ctakes.core.cr```  
**Parent class:** ```org.apache.uima.collection.CollectionReader_ImplBase```  
**Products:** Document Id  

No available configuration parameters.  

</details>


---
## Annotation Engines

### CCDA Sectionizer
<details>
<summary>Annotates Document Sections by detecting Section Headers using Regular Expressions provided in a File.</summary>

**Source class:** [```CDASegmentAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/CDASegmentAnnotator.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Document Id  
**Products:** Section  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|sections_file|Path to File that contains the section header mappings|String|No|src/user/resources/org/apache/ctakes/core/sections/ccda_sections.txt|

</details>


### End of Line Sentence Splitter
<details>
<summary>Re-annotates Sentences based upon short lines, preventing a Sentence from spanning over an intentional line break.</summary>

**Source class:** [```EolSentenceFixer```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/EolSentenceFixer.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Sentence  

No available configuration parameters.  

</details>


### LabValueFinder
<details>
<summary>Associates Lab Mentions with values.</summary>

**Source class:** [```LabValueFinder```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/LabValueFinder.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Section, Base Token, Identified Annotation  
**Products:** Generic Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|labTUIs|TUIs indicating lab measurements|String[]|Yes||
|allSections|Use all Annotatable sections.  This ignores the value of sections|String|No|true|
|excludeCUIs|CUIs not indicating specific lab measurements|String[]|No||
|maxLineCount|Maximum newlines between lab and value|int|No||
|sections|Annotatable sections|String[]|No||
|useDrugs|Use Medications in addition to Labs.|String|No|false|
|valueWords|Words indicating values|String[]|No||

</details>


### List Annotator
<details>
<summary>Annotates formatted List Sections by detecting them using Regular Expressions provided in an input File.</summary>

**Source class:** [```ListAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/ListAnnotator.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Section  
**Products:** List  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|LIST_TYPES_PATH|path to a file containing a list of regular expressions and corresponding list types.|String|Yes|org/apache/ctakes/core/list/ DefaultListRegex.bsv|

</details>


### List Entry Negator
<details>
<summary>Checks List Entries for negation, which may be exhibited differently from unstructured negation.</summary>

**Source class:** [```ListEntryNegator```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/ListEntryNegator.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** List, Identified Annotation  

No available configuration parameters.  

</details>


### List Paragraph Fixer
<details>
<summary>Re-annotates Paragraphs based upon existing Lists, preventing a Paragraph from spanning more than one List.</summary>

**Source class:** [```ListParagraphFixer```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/ListParagraphFixer.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** List, Sentence  

No available configuration parameters.  

</details>


### List Sentence Splitter
<details>
<summary>Re-annotates Sentences based upon existing List Entries, preventing a Sentence from spanning more than one List Entry.</summary>

**Source class:** [```ListSentenceFixer```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/ListSentenceFixer.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** List, Sentence  

No available configuration parameters.  

</details>


### PTB Tokenizer
<details>
<summary>Annotates Document Penn TreeBank Tokens.</summary>

**Source class:** [```TokenizerAnnotatorPTB```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/TokenizerAnnotatorPTB.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Section, Sentence  
**Products:** Base Token  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|SegmentsToSkip|Set of segments that can be skipped|String[]|No||

</details>


### Paragraph Annotator
<details>
<summary>Annotates Paragraphs by detecting them using Regular Expressions provided in an input File or by empty text lines.</summary>

**Source class:** [```ParagraphAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/ParagraphAnnotator.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Section  
**Products:** Paragraph  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|PARAGRAPH_TYPES_PATH|path to a file containing a list of regular expressions and corresponding paragraph types.|String|No||

</details>


### Paragraph Sentence Splitter
<details>
<summary>Re-annotates Sentences based upon existing Paragraphs, preventing a Sentence from spanning more than one Paragraph.</summary>

**Source class:** [```ParagraphSentenceFixer```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/ParagraphSentenceFixer.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Paragraph, Sentence  

No available configuration parameters.  

</details>


### Prose Sentence Detector
<details>
<summary>Sentence detector that uses B I O for determination.  Useful for documents in which newlines may not indicate sentence boundaries.</summary>

**Source class:** [```SentenceDetectorAnnotatorBIO```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/SentenceDetectorAnnotatorBIO.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** ```org.cleartk.ml.CleartkAnnotator```  
**Dependencies:** Section  
**Products:** Sentence  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|FeatureConfiguration||FEAT_CONFIG|No||
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|TokenFilename||String|No||

</details>


### Regex Sectionizer
<details>
<summary>Annotates Document Sections by detecting Section Headers using Regular Expressions provided in a Bar-Separated-Value (BSV) File.</summary>

**Source class:** [```BsvRegexSectionizer```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/BsvRegexSectionizer.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** [```org.apache.ctakes.core.ae.RegexSectionizer```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/RegexSectionizer.java)  
**Products:** Section  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|SectionsBsv|path to a BSV file containing a list of regular expressions and corresponding section types.|String|Yes|org/apache/ctakes/core/sections/ DefaultSectionRegex.bsv|
|TagDividers|True if lines of divider characters ____ , ---- , === should divide sections|boolean|No|true|

</details>


### Sectionizer
<details>
<summary>Annotates Document Sections by detecting Section Headers in template.</summary>

**Source class:** [```SectionSegmentAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/SectionSegmentAnnotator.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** ```org.apache.uima.analysis_component.JCasAnnotator_ImplBase```  
**Products:** Section  

No available configuration parameters.  

</details>


### Sentence Detector
<details>
<summary>Annotates Sentences based upon an OpenNLP model.</summary>

**Source class:** [```SentenceDetector```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/SentenceDetector.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Section  
**Products:** Sentence  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|SentenceModelFile|Path to sentence detector model file|String|Yes|org/apache/ctakes/core/models/sentdetect/ sd-med-model.zip|
|SegmentsToSkip|Set of segments that can be skipped|String[]|No||

</details>


### Single Sectionizer
<details>
<summary>Annotates Document as a single Section.</summary>

**Source class:** [```SimpleSegmentAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/SimpleSegmentAnnotator.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Products:** Section  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|SegmentID|Name to give to all segments|String|No|SIMPLE_SEGMENT|

</details>


### Tag Sectionizer
<details>
<summary>Annotates Document Sections by detecting start and end Section Tags.</summary>

**Source class:** [```SimpleSegmentWithTagsAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/SimpleSegmentWithTagsAnnotator.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** ```org.apache.uima.analysis_component.JCasAnnotator_ImplBase```  
**Products:** Section  

No available configuration parameters.  

</details>


### Thread Safe Sentence Detector
<details>
<summary>Annotates Sentences based upon an OpenNLP model.</summary>

**Source class:** [```ThreadSafeSentenceDetector```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/concurrent/ThreadSafeSentenceDetector.java)  
**Source package:** ```org.apache.ctakes.core.concurrent```  
**Parent class:** [```org.apache.ctakes.core.ae.SentenceDetector```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/SentenceDetector.java)  
**Dependencies:** Section  
**Products:** Sentence  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|SentenceModelFile|Path to sentence detector model file|String|Yes|org/apache/ctakes/core/models/sentdetect/ sd-med-model.zip|
|SegmentsToSkip|Set of segments that can be skipped|String[]|No||

</details>


### Thread Safe Sentence Detector BIO
<details>
<summary>Thread safe sentence detector that uses B I O for determination.  Useful for documents in which newlines may not indicate sentence boundaries.</summary>

**Source class:** [```ThreadSafeSentenceDetectorBio```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/concurrent/ThreadSafeSentenceDetectorBio.java)  
**Source package:** ```org.apache.ctakes.core.concurrent```  
**Parent class:** [```org.apache.ctakes.core.ae.SentenceDetectorAnnotatorBIO```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/SentenceDetectorAnnotatorBIO.java)  
**Dependencies:** Section  
**Products:** Sentence  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|FeatureConfiguration||FEAT_CONFIG|No||
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|TokenFilename||String|No||

</details>


### Tokenizer
<details>
<summary>Annotates Document Tokens.</summary>

**Source class:** [```TokenizerAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/TokenizerAnnotator.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** ```org.apache.uima.analysis_component.JCasAnnotator_ImplBase```  
**Dependencies:** Section  
**Products:** Base Token  

No available configuration parameters.  

</details>


---
## Output Writers

### CUI Count Writer
<details>
<summary>Writes a two-column BSV file containing CUIs and their total counts in a document.</summary>

**Source class:** [```CuiCountFileWriter```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/CuiCountFileWriter.java)  
**Source package:** ```org.apache.ctakes.core.cc```  
**Parent class:** ```org.apache.uima.fit.component.CasConsumer_ImplBase```  
**Dependencies:** Document Id, Identified Annotation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|OutputDirectory|Directory for all output files.|String|No||

</details>


### CUI List Writer
<details>
<summary>Writes a list of CUIs, covered text and preferred text to files.</summary>

**Source class:** [```CuiListFileWriter```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/CuiListFileWriter.java)  
**Source package:** ```org.apache.ctakes.core.cc```  
**Parent class:** [```org.apache.ctakes.core.cc.AbstractJCasFileWriter```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/AbstractJCasFileWriter.java)  
**Dependencies:** Document Id, Sentence, Base Token  
**Usables:** Document Id Prefix, Identified Annotation, Event, Timex, Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|OutputDirectory|Directory for all output files.|File|Yes||
|SubDirectory|SubDirectory for files.|String|No||

</details>


### Document Text Writer
<details>
<summary>Writes Text files with original text from the document.</summary>

**Source class:** [```FilesInDirectoryCasConsumer```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/FilesInDirectoryCasConsumer.java)  
**Source package:** ```org.apache.ctakes.core.cc```  
**Parent class:** ```org.apache.uima.collection.CasConsumer_ImplBase```  
**Dependencies:** Document Id  

No available configuration parameters.  

</details>


### Document Text Writer (Dir)
<details>
<summary>Writes Text files with original text from the document in a specified directory.</summary>

**Source class:** [```NormalizedFilesInDirectoryCasConsumer```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/NormalizedFilesInDirectoryCasConsumer.java)  
**Source package:** ```org.apache.ctakes.core.cc```  
**Parent class:** ```org.apache.uima.collection.CasConsumer_ImplBase```  
**Dependencies:** Document Id, Base Token  

No available configuration parameters.  

</details>


### HTML Table Writer
<details>
<summary>Writes HTML files with a Table representation of extracted information.</summary>

**Source class:** [```HtmlTableCasConsumer```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/HtmlTableCasConsumer.java)  
**Source package:** ```org.apache.ctakes.core.cc```  
**Parent class:** ```org.apache.uima.collection.CasConsumer_ImplBase```  
**Dependencies:** Base Token  

No available configuration parameters.  

</details>


### HTML Writer
<details>
<summary>Writes html files with document text and simple markups (Semantic Group, CUI, Negation).</summary>

**Source class:** [```HtmlTextWriter```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/html/HtmlTextWriter.java)  
**Source package:** ```org.apache.ctakes.core.cc.html```  
**Parent class:** [```org.apache.ctakes.core.cc.AbstractJCasFileWriter```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/AbstractJCasFileWriter.java)  
**Dependencies:** Document Id, Sentence, Base Token  
**Usables:** Document Id Prefix, Identified Annotation, Event, Timex, Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|OutputDirectory|Directory for all output files.|File|Yes||
|SubDirectory|SubDirectory for files.|String|No||

</details>


### HTML Writer
<details>
<summary>Writes html files with document text and simple markups (Semantic Group, CUI, Negation).</summary>

**Source class:** [```HtmlTextWriter```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/pretty/html/HtmlTextWriter.java)  
**Source package:** ```org.apache.ctakes.core.cc.pretty.html```  
**Parent class:** [```org.apache.ctakes.core.cc.AbstractJCasFileWriter```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/AbstractJCasFileWriter.java)  
**Dependencies:** Document Id, Sentence, Base Token  
**Usables:** Document Id Prefix, Identified Annotation, Event, Timex, Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|OutputDirectory|Directory for all output files.|File|Yes||
|SubDirectory|SubDirectory for files.|String|No||

</details>


### I2b2JdbcWriter
<details>
<summary>Writes UMLS Concepts to a standard I2B2 Observation_Fact table.</summary>

**Source class:** [```I2b2JdbcWriter```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/jdbc/i2b2/I2b2JdbcWriter.java)  
**Source package:** ```org.apache.ctakes.core.cc.jdbc.i2b2```  
**Parent class:** [```org.apache.ctakes.core.cc.jdbc.AbstractJCasJdbcWriter```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/jdbc/AbstractJCasJdbcWriter.java)  
**Dependencies:** Identified Annotation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|DbDriver|JDBC driver ClassName.|String|Yes||
|DbPass|Password for database authentication.|String|Yes||
|DbUrl|JDBC URL that specifies database network location and name.|String|Yes||
|DbUser|Username for database authentication.|String|Yes||
|FactOutputTable|Name of the Observation_Fact table for writing output.|String|Yes||
|BatchSize|Number of statements to use in a batch.  0 or 1 denotes that batches should not be used.|String|No||
|KeepAlive|Flag that determines whether to keep JDBC connection open no matter what.|String|No||
|RepeatCuis|Repeat Concepts with the same Cui but possibly different Semantic Type or Preferred Text.|boolean|No||

</details>


### JDBC Writer (Template)
<details>
<summary>Stores extracted information and document metadata in a database.</summary>

**Source class:** [```JdbcWriterTemplate```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/JdbcWriterTemplate.java)  
**Source package:** ```org.apache.ctakes.core.cc```  
**Parent class:** [```org.apache.ctakes.core.cc.AbstractJdbcWriter```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/AbstractJdbcWriter.java)  
**Dependencies:** Document Id, Identified Annotation  

No available configuration parameters.  

</details>


### Medication Table Writer
<details>
<summary>Writes a table of Medication information to file, sorted by character index.</summary>

**Source class:** [```MedicationTableFileWriter```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/MedicationTableFileWriter.java)  
**Source package:** ```org.apache.ctakes.core.cc```  
**Parent class:** [```org.apache.ctakes.core.cc.AbstractTableFileWriter```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/AbstractTableFileWriter.java)  
**Dependencies:** Document Id, Identified Annotation  
**Usables:** Document Id Prefix  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|OutputDirectory|Directory for all output files.|File|Yes||
|SubDirectory|SubDirectory for files.|String|No||
|TableType|Type of Table to write to File. Possible values are: BSV, CSV, HTML, TAB|String|No||

</details>


### Pretty Text Writer
<details>
<summary>Writes text files with document text and simple markups (POS, Semantic Group, CUI, Negation).</summary>

**Source class:** [```PrettyTextWriterFit```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/pretty/plaintext/PrettyTextWriterFit.java)  
**Source package:** ```org.apache.ctakes.core.cc.pretty.plaintext```  
**Parent class:** [```org.apache.ctakes.core.cc.AbstractJCasFileWriter```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/AbstractJCasFileWriter.java)  
**Dependencies:** Document Id, Sentence, Base Token  
**Usables:** Document Id Prefix, Identified Annotation, Event, Timex, Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|OutputDirectory|Directory for all output files.|File|Yes||
|SubDirectory|SubDirectory for files.|String|No||

</details>


### Pretty Text Writer (UIMA)
<details>
<summary>Writes text files with document text and simple markups (POS, Semantic Group, CUI, Negation).</summary>

**Source class:** [```PrettyTextWriterUima```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/pretty/plaintext/PrettyTextWriterUima.java)  
**Source package:** ```org.apache.ctakes.core.cc.pretty.plaintext```  
**Parent class:** ```org.apache.uima.collection.CasConsumer_ImplBase```  
**Dependencies:** Document Id, Sentence, Base Token  
**Usables:** Identified Annotation, Event, Timex, Temporal Relation  

No available configuration parameters.  

</details>


### Property Text Writer
<details>
<summary>Writes text files with lists of annotations and properties (POS, Semantic Group, CUI, Negation).</summary>

**Source class:** [```PropertyTextWriterFit```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/property/plaintext/PropertyTextWriterFit.java)  
**Source package:** ```org.apache.ctakes.core.cc.property.plaintext```  
**Parent class:** ```org.apache.uima.fit.component.CasConsumer_ImplBase```  
**Dependencies:** Document Id, Sentence, Identified Annotation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|OutputDirectory|Directory for all output files.|String|No||

</details>


### Property Text Writer (UIMA)
<details>
<summary>Writes text files with lists of annotations and properties (POS, Semantic Group, CUI, Negation).</summary>

**Source class:** [```PropertyTextWriterUima```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/property/plaintext/PropertyTextWriterUima.java)  
**Source package:** ```org.apache.ctakes.core.cc.property.plaintext```  
**Parent class:** ```org.apache.uima.collection.CasConsumer_ImplBase```  
**Dependencies:** Document Id, Sentence, Identified Annotation  

No available configuration parameters.  

</details>


### Semantic Table Writer
<details>
<summary>Writes a table of Annotation information to file, grouped by Semantic Type.</summary>

**Source class:** [```SemanticTableFileWriter```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/SemanticTableFileWriter.java)  
**Source package:** ```org.apache.ctakes.core.cc```  
**Parent class:** [```org.apache.ctakes.core.cc.AbstractTableFileWriter```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/AbstractTableFileWriter.java)  
**Dependencies:** Document Id, Identified Annotation  
**Usables:** Document Id Prefix  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|OutputDirectory|Directory for all output files.|File|Yes||
|SubDirectory|SubDirectory for files.|String|No||
|TableType|Type of Table to write to File. Possible values are: BSV, CSV, HTML, TAB|String|No||

</details>


### Sentences Writer
<details>
<summary>Writes Text files with original text from the document, sentence by sentence.</summary>

**Source class:** [```SentenceTokensPrinter```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/SentenceTokensPrinter.java)  
**Source package:** ```org.apache.ctakes.core.cc```  
**Parent class:** ```org.apache.uima.collection.CasConsumer_ImplBase```  
**Dependencies:** Document Id, Sentence, Base Token  

No available configuration parameters.  

</details>


### Text Span Writer
<details>
<summary>Writes BSV files with original text for extracted annotations and their span offsets.</summary>

**Source class:** [```TextSpanWriter```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/TextSpanWriter.java)  
**Source package:** ```org.apache.ctakes.core.cc```  
**Parent class:** ```org.apache.uima.fit.component.CasConsumer_ImplBase```  
**Dependencies:** Identified Annotation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|OutputDirectory|Directory for all output files.|String|No||

</details>


### Token Offset Writer
<details>
<summary>Writes a two-column BSV file containing Begin and End offsets of tokens in a document.</summary>

**Source class:** [```TokenOffsetsCasConsumer```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/TokenOffsetsCasConsumer.java)  
**Source package:** ```org.apache.ctakes.core.cc```  
**Parent class:** ```org.apache.uima.collection.CasConsumer_ImplBase```  
**Dependencies:** Document Id, Base Token  

No available configuration parameters.  

</details>


### Token Table Writer
<details>
<summary>Writes a table of base tokens and their spans in a directory tree.</summary>

**Source class:** [```TokenTableFileWriter```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/TokenTableFileWriter.java)  
**Source package:** ```org.apache.ctakes.core.cc```  
**Parent class:** [```org.apache.ctakes.core.cc.AbstractTableFileWriter```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/AbstractTableFileWriter.java)  
**Usables:** Document Id Prefix, Base Token  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|OutputDirectory|Directory for all output files.|File|Yes||
|SubDirectory|SubDirectory for files.|String|No||
|TableType|Type of Table to write to File. Possible values are: BSV, CSV, HTML, TAB|String|No||

</details>


### Word Count Writer
<details>
<summary>Writes a two-column BSV file containing Words and their total counts in a document.</summary>

**Source class:** [```TokenFreqCasConsumer```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/TokenFreqCasConsumer.java)  
**Source package:** ```org.apache.ctakes.core.cc```  
**Parent class:** ```org.apache.uima.collection.CasConsumer_ImplBase```  
**Dependencies:** Base Token  

No available configuration parameters.  

</details>


### XMI Writer
<details>
<summary>Writes XMI files with full representation of input text and all extracted information.</summary>

**Source class:** [```XmiWriterCasConsumerCtakes```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/XmiWriterCasConsumerCtakes.java)  
**Source package:** ```org.apache.ctakes.core.cc```  
**Parent class:** ```org.apache.uima.fit.component.CasConsumer_ImplBase```  
**Dependencies:** Document Id  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|OutputDirectory|Output directory to write xmi files|File|Yes||

</details>


### XMI Writer (Dir Tree)
<details>
<summary>Writes XMI files with full representation of input text and all extracted information.</summary>

**Source class:** [```FileTreeXmiWriter```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/FileTreeXmiWriter.java)  
**Source package:** ```org.apache.ctakes.core.cc```  
**Parent class:** [```org.apache.ctakes.core.cc.AbstractJCasFileWriter```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/AbstractJCasFileWriter.java)  
**Dependencies:** Document Id  
**Usables:** Document Id Prefix  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|OutputDirectory|Directory for all output files.|File|Yes||
|SubDirectory|SubDirectory for files.|String|No||

</details>


### XMI Writer 2
<details>
<summary>Writes XMI files with full representation of input text and all extracted information.</summary>

**Source class:** [```CasConsumer```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/CasConsumer.java)  
**Source package:** ```org.apache.ctakes.core.cc```  
**Parent class:** ```org.apache.uima.collection.CasConsumer_ImplBase```  
**Dependencies:** Document Id  

No available configuration parameters.  

</details>


---
## Utilities

### Annotation Remover
<details>
<summary>Removes annotations of a given type from the JCas.</summary>

**Source class:** [```FilterAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/FilterAnnotator.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** ```org.apache.uima.analysis_component.JCasAnnotator_ImplBase```  
**Dependencies:** Base Token  

No available configuration parameters.  

</details>


### CommandRunner
<details>
<summary>Runs an external process.</summary>

**Source class:** [```CommandRunner```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/CommandRunner.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** [```org.apache.ctakes.core.ae.AbstractCommandRunner```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/AbstractCommandRunner.java)  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|OutputDirectory|Directory for all output files.|File|Yes||
|Command|A full command line to be executed. Make sure to quote.|String|No||
|CommandDir|The Command Executable's directory.|String|No||
|Log|A name for the streaming logger.  Default is the Command.|String|No||
|LogFile|File to which cTAKES output should be sent.|String|No||
|Pause|Pause for some seconds.  Default is 0|int|No||
|PerDoc|yes to run the command once per document. Default is no.|String|No|no|
|SetJavaHome|Set JAVA_HOME to the Java running cTAKES.  Default is yes.|String|No|yes|
|Wait|Wait for the process to finish.  Default is no.|String|No|no|
|WorkingDir|The Working Directory directory.|String|No||

</details>


### CtakesRunner
<details>
<summary>Starts a new instance of cTAKES with the given piper parameters.</summary>

**Source class:** [```CtakesRunner```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/CtakesRunner.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** [```org.apache.ctakes.core.ae.PausableFileLoggerAE```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/PausableFileLoggerAE.java)  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|OutputDirectory|Directory for all output files.|File|Yes||
|Pipeline|Piper parameters. Make sure to quote.|String|Yes||
|LogFile|File to which cTAKES output should be sent.|String|No||
|Pause|Pause for some seconds.  Default is 0|int|No||
|Wait|Wait for the process to finish.  Default is no.|String|No|no|

</details>


### Deprecated Finished Logger
<details>
<summary>use FinishedLogger in (sub) package log.</summary>

**Source class:** [```FinishedLogger```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/util/FinishedLogger.java)  
**Source package:** ```org.apache.ctakes.core.util```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  

No available configuration parameters.  

</details>


### Document ID Printer
<details>
<summary>Logs the Document ID to Log4j and Standard Output.</summary>

**Source class:** [```DocumentIdPrinterAnalysisEngine```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/DocumentIdPrinterAnalysisEngine.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Document Id  

No available configuration parameters.  

</details>


### ExitForcer
<details>
<summary>Forcibly Exits cTAKES.  Use only at the end of a pipeline.</summary>

**Source class:** [```ExitForcer```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/ExitForcer.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** [```org.apache.ctakes.core.ae.inert.PausableAE```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/inert/PausableAE.java)  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|ForceExit|Forcibly exits the system when the value is yes.  Yes by default.|String|No|yes|
|Pause|Pause for some seconds.  Default is 0|int|No||
|Wait|Wait for the process to finish.  Default is no.|String|No|no|

</details>


### Finished Logger
<details>
<summary>Writes a banner message COMPLETE to the log when all processing is finished.</summary>

**Source class:** [```FinishedLogger```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/util/log/FinishedLogger.java)  
**Source package:** ```org.apache.ctakes.core.util.log```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  

No available configuration parameters.  

</details>


### JCas Copy Annotator
<details>
<summary>Copies document text and all annotations into a new JCas.</summary>

**Source class:** [```CopyAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/CopyAnnotator.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|dataBindMap|Mapping between source methods and destination methods in a bar (\"|\") separated format|String[]|Yes||
|destObjClass|Name of destination class|String|Yes||
|srcObjClass|Name of source class|String|Yes||

</details>


### Knowtator XML Reader (SHARP)
<details>
<summary>Reads annotations from SHARP schema Knowtator XML files in a directory.</summary>

**Source class:** [```SHARPKnowtatorXMLReader```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/SHARPKnowtatorXMLReader.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Products:** Identified Annotation, Event, Timex, Location Relation, Degree Relation, Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|SetDefaults|whether or not to set default attribute values if no annotation is present|boolean|Yes||
|TextDirectory|directory containing the text files (if DocumentIDs are just filenames); defaults to assuming that DocumentIDs are full file paths|File|No||

</details>


### MrsDrSentenceJoiner
<details>
<summary>Joins Sentences with person titles Mr. Mrs. Dr. that have been split by SentenceDetectorBIO.</summary>

**Source class:** [```MrsDrSentenceJoiner```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/MrsDrSentenceJoiner.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Sentence  

No available configuration parameters.  

</details>


### Null Annotator
<details>
<summary>Does absolutely nothing.</summary>

**Source class:** [```NullAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/NullAnnotator.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** ```org.apache.uima.analysis_component.JCasAnnotator_ImplBase```  

No available configuration parameters.  

</details>


### Overlap Annotator
<details>
<summary>Removes or modifies annotations that overlap.</summary>

**Source class:** [```OverlapAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/OverlapAnnotator.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** ```org.apache.uima.analysis_component.JCasAnnotator_ImplBase```  
**Dependencies:** Base Token  

No available configuration parameters.  

</details>


### PatientNoteCollector
<details>
<summary>Caches each Document JCas in a Patient JCas as a View.</summary>

**Source class:** [```PatientNoteCollector```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/patient/PatientNoteCollector.java)  
**Source package:** ```org.apache.ctakes.core.patient```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  

No available configuration parameters.  

</details>


### PiperFileRunEngine
<details>
<summary>Analysis Engine that executes the PiperFileRunner.  Kludge for desc files (CPE).</summary>

**Source class:** [```PiperFileRunEngine```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/PiperFileRunEngine.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|PiperParams|Command Line Parameters normally used to run a piper file.|String|Yes||

</details>


### PythonPipper
<details>
<summary>Will pip a specified python package.</summary>

**Source class:** [```PythonPipper```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/PythonPipper.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** [```org.apache.ctakes.core.ae.PythonRunner```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/PythonRunner.java)  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|OutputDirectory|Directory for all output files.|File|Yes||
|PipPackage|Path of the python package to pip.|String|Yes||
|Command|A full command line to be executed. Make sure to quote.|String|No||
|CommandDir|The Command Executable's directory.|String|No||
|Log|A name for the streaming logger.  Default is the Command.|String|No||
|LogFile|File to which cTAKES output should be sent.|String|No||
|Pause|Pause for some seconds.  Default is 0|int|No||
|PerDoc|yes to run the command once per document. Default is no.|String|No|no|
|VirtualEnv|Path to Python virtual environment.|String|No||
|Wait|Wait for the process to finish.  Default is no.|String|No|no|
|WorkingDir|The Working Directory directory.|String|No||

</details>


### PythonRunner
<details>
<summary>Starts a Python process with the given parameters.</summary>

**Source class:** [```PythonRunner```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/PythonRunner.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** [```org.apache.ctakes.core.ae.AbstractCommandRunner```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/AbstractCommandRunner.java)  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|OutputDirectory|Directory for all output files.|File|Yes||
|Command|A full command line to be executed. Make sure to quote.|String|No||
|CommandDir|The Command Executable's directory.|String|No||
|Log|A name for the streaming logger.  Default is the Command.|String|No||
|LogFile|File to which cTAKES output should be sent.|String|No||
|Pause|Pause for some seconds.  Default is 0|int|No||
|PerDoc|yes to run the command once per document. Default is no.|String|No|no|
|VirtualEnv|Path to Python virtual environment.|String|No||
|Wait|Wait for the process to finish.  Default is no.|String|No|no|
|WorkingDir|The Working Directory directory.|String|No||

</details>


### Start or Finish Logger
<details>
<summary>Simple Annotator to place before and after other annotators that do not Log their Start and Finish.</summary>

**Source class:** [```StartFinishLogger```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/StartFinishLogger.java)  
**Source package:** ```org.apache.ctakes.core.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|LOGGER_NAME|provides the full name of the Annotator Engine for which start / end logging should be done.|String|Yes|StartEndProgressLogger|
|IS_START|indicates whether this should log a start.|Boolean|No||
|LOGGER_TASK|provides the descriptive purpose of the Annotator Engine for which start / end logging should be done.|String|No|Processing ...|

</details>


---
## Piper Files

### Default Tokenizer Pipeline
<details>
<summary> Commands and parameters for a small tokenization pipeline.</summary>

[Default Tokenizer Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-core/src/user/resources/org/apache/ctakes/core/pipeline/DefaultTokenizerPipeline.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters for a small tokenization pipeline. }}$<br>
> <br>
> $\textcolor{green}{\textbf{add}}$ [SimpleSegmentAnnotator](ctakes-core.md#Single-Sectionizer)<br>
> $\textcolor{green}{\textbf{add}}$ [SentenceDetector](ctakes-core.md#Sentence-Detector)<br>
> $\textcolor{green}{\textbf{add}}$ [TokenizerAnnotatorPTB](ctakes-core.md#PTB-Tokenizer)<br>
</details>


### Full Tokenizer Pipeline
<details>
<summary> Commands and parameters for a small tokenization pipeline with sections, paragraphs and lists.</summary>

[Full Tokenizer Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-core/src/user/resources/org/apache/ctakes/core/pipeline/FullTokenizerPipeline.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters for a small tokenization pipeline with sections, paragraphs and lists. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Annotate sections by known regex }}$<br>
> $\textcolor{green}{\textbf{add}}$ [BsvRegexSectionizer](ctakes-core.md#Regex-Sectionizer)<br>
> <br>
> $\textcolor{gray}{\textsf{// The sentence detector needs our custom model path, otherwise default values are used. }}$<br>
> $\textcolor{gray}{\textsf{//add SentenceDetectorAnnotatorBIO classifierJarPath=/org/apache/ctakes/core/models/sentdetect/model.jar }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// The SentenceDetectorAnnotatorBIO is a "lumper" that works well for notes in which end of line does not indicate a sentence. }}$<br>
> $\textcolor{gray}{\textsf{// If that is not your case, then you may get better results using the more standard SentenceDetector }}$<br>
> $\textcolor{green}{\textbf{add}}$ [SentenceDetector](ctakes-core.md#Sentence-Detector)<br>
> <br>
> $\textcolor{gray}{\textsf{// By default, paragraphs are parsed using empty lines as separators and Part \\#: }}$<br>
> $\textcolor{green}{\textbf{add}}$ [ParagraphAnnotator](ctakes-core.md#Paragraph-Annotator)<br>
> $\textcolor{gray}{\textsf{// Fix sentences so that no sentence spans across two or more paragraphs. }}$<br>
> $\textcolor{green}{\textbf{add}}$ [ParagraphSentenceFixer](ctakes-core.md#Paragraph-Sentence-Splitter)<br>
> <br>
> $\textcolor{gray}{\textsf{// Use regular expressions created for the Pitt notes to discover formatted lists and tables. }}$<br>
> $\textcolor{green}{\textbf{add}}$ [ListAnnotator](ctakes-core.md#List-Annotator)<br>
> $\textcolor{gray}{\textsf{// Fix sentences so that no sentence spans across two or more list entries. }}$<br>
> $\textcolor{green}{\textbf{add}}$ [ListSentenceFixer](ctakes-core.md#List-Sentence-Splitter)<br>
> <br>
> $\textcolor{gray}{\textsf{// Now we can finally tokenize, tag parts of speech and chunk using adjusted sentences. }}$<br>
> $\textcolor{green}{\textbf{add}}$ [TokenizerAnnotatorPTB](ctakes-core.md#PTB-Tokenizer)<br>
</details>


### Ts Default Tokenizer Pipeline
<details>
<summary> Commands and parameters for a small thread-safe tokenization pipeline.</summary>

[Ts Default Tokenizer Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-core/src/user/resources/org/apache/ctakes/core/pipeline/TsDefaultTokenizerPipeline.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters for a small thread-safe tokenization pipeline. }}$<br>
> <br>
> $\textcolor{green}{\textbf{add}}$ [SimpleSegmentAnnotator](ctakes-core.md#Single-Sectionizer)<br>
> $\textcolor{green}{\textbf{add}}$ $\textcolor{blue}{\textsf{concurrent.ThreadSafeSentenceDetector}}$<br>
> $\textcolor{green}{\textbf{add}}$ [TokenizerAnnotatorPTB](ctakes-core.md#PTB-Tokenizer)<br>
</details>


### Ts Full Tokenizer Pipeline
<details>
<summary> Commands and parameters for a small thread-safe tokenization pipeline with sections, paragraphs and lists.</summary>

[Ts Full Tokenizer Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-core/src/user/resources/org/apache/ctakes/core/pipeline/TsFullTokenizerPipeline.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters for a small thread-safe tokenization pipeline with sections, paragraphs and lists. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Annotate sections by known regex }}$<br>
> $\textcolor{green}{\textbf{add}}$ [BsvRegexSectionizer](ctakes-core.md#Regex-Sectionizer)<br>
> <br>
> $\textcolor{gray}{\textsf{// The sentence detector needs our custom model path, otherwise default values are used. }}$<br>
> $\textcolor{gray}{\textsf{//add concurrent.ThreadSafeSentenceDetectorBio classifierJarPath=/org/apache/ctakes/core/models/sentdetect/model.jar }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// The SentenceDetectorAnnotatorBIO is a "lumper" that works well for notes in which end of line does not indicate a sentence. }}$<br>
> $\textcolor{gray}{\textsf{// If that is not your case, then you may get better results using the more standard SentenceDetector }}$<br>
> $\textcolor{green}{\textbf{add}}$ $\textcolor{blue}{\textsf{concurrent.ThreadSafeSentenceDetector}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// By default, paragraphs are parsed using empty lines as separators and Part \\#: }}$<br>
> $\textcolor{green}{\textbf{add}}$ [ParagraphAnnotator](ctakes-core.md#Paragraph-Annotator)<br>
> $\textcolor{gray}{\textsf{// Fix sentences so that no sentence spans across two or more paragraphs. }}$<br>
> $\textcolor{green}{\textbf{add}}$ [ParagraphSentenceFixer](ctakes-core.md#Paragraph-Sentence-Splitter)<br>
> <br>
> $\textcolor{gray}{\textsf{// Use regular expressions created for the Pitt notes to discover formatted lists and tables. }}$<br>
> $\textcolor{green}{\textbf{add}}$ [ListAnnotator](ctakes-core.md#List-Annotator)<br>
> $\textcolor{gray}{\textsf{// Fix sentences so that no sentence spans across two or more list entries. }}$<br>
> $\textcolor{green}{\textbf{add}}$ [ListSentenceFixer](ctakes-core.md#List-Sentence-Splitter)<br>
> <br>
> $\textcolor{gray}{\textsf{// Now we can finally tokenize, tag parts of speech and chunk using adjusted sentences. }}$<br>
> $\textcolor{green}{\textbf{add}}$ [TokenizerAnnotatorPTB](ctakes-core.md#PTB-Tokenizer)<br>
</details>


