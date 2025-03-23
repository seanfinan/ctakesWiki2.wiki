A Collection Reader is the first component in a [Pipeline](Introduction-to-Pipelines)
that reads documents for the rest of the pipeline to process.  A reader can read documents from files on disk,
cells in a database, lines in a file, content on the internet, text typed at a prompt, and so forth.  
The table below contains readers that come with cTAKES.


| Name | Description |
|---|---|
|[Database Reader](ctakes-ytex#Database-Reader)|Read documents from a database.|
|[Dependency File Reader](ctakes-dependency-parser#Dependency-File-Reader)|Reads in dependency tree training/test data in a tab-delimited format.|
|[FhirJsonFileReader](ctakes-fhir#FhirJsonFileReader)|Reads fhir information from json.|
|[FhirXmlFileReader](ctakes-fhir#FhirXmlFileReader)|Reads fhir information from xml.|
|[File Tree Reader](ctakes-core#File-Tree-Reader)|Reads document texts from text files in a directory tree.|
|[Files in Dir Cycle Reader](ctakes-core#Files-in-Dir-Cycle-Reader)|Reads document texts from text files in a directory, repeating for a number of iterations.|
|[Files in Dir Reader](ctakes-core#Files-in-Dir-Reader)|Reads document texts from text files in a directory.|
|[JDBC Note Table Reader](ctakes-core#JDBC-Note-Table-Reader)|Reads document texts from database table's fields.|
|[JDBC Reader](ctakes-core#JDBC-Reader)|Reads document texts from database text fields.|
|[Lines in File Reader](ctakes-core#Lines-in-File-Reader)|Reads a document texts from a single text file, treating each line as a document.|
|[Lucene Field Reader](ctakes-core#Lucene-Field-Reader)|Reads document texts from Lucene text fields.|
|[NegEx Corpus Reader](ctakes-assertion#NegEx-Corpus-Reader)|Reads lines from file named by AssertionConst.NEGEX_CORPUS|
|[OpenNLP POS Reader](ctakes-pos-tagger#OpenNLP-POS-Reader)|Reads in part-of-speech training/test data in the OpenNLP format.|
|[Text Files Reader](ctakes-core#Text-Files-Reader)|Reads document texts from text files specified in a provided list.|
|[XMI in Dir Reader (1)](ctakes-core#XMI-in-Dir-Reader-(1))|Reads document texts and annotations from XMI files in a directory.|
|[XMI in Dir Reader (2)](ctakes-assertion#XMI-in-Dir-Reader-(2))|Reads document texts and annotations from XMI files in a directory.|
|[XMI Reader (1)](ctakes-core#XMI-Reader-(1))|Reads document texts and annotations from XMI files specified in a provided list.|
|[XMI Reader (2)](ctakes-dependency-parser#XMI-Reader-(2))|Reads document texts and annotations from XMI files specified in a provided list.|
|[XMI Reader (3)](ctakes-relation-extractor#XMI-Reader-(3))|Reads document texts and annotations from XMI files specified in a provided list.|
|[XMI Reader (4)](ctakes-assertion#XMI-Reader-(4))|Reads document texts and annotations from XMI files specified in a provided list.|
|[XMI Tree Reader](ctakes-core#XMI-Tree-Reader)|Reads document texts and annotations from XMI files in a directory tree.|
