
The Default Clinical Pipeline produces the most commonly desired output from cTAKES.  
This includes annotations for Anatomical sites, Signs/Symptoms,
Procedures, Diseases/Disorders and Medications.
For each annotation there are normalized UMLS CUIs, plus values for negation, uncertainty and subject.  
The Default ClinicalPipeline is a great place for the new user of a binary installation to start.
New developers should look at the ctakes-examples project to start.

```mermaid
graph TD;
    G[Single Sectionizer]
    G --> H[Sentence Detector]
    H --> I[PTB Tokenizer]
    I --> J[Finds tokens based upon context. Time, Date, Roman numeral, Fraction, Range, Measurement, Person title]
    J --> K[Part of Speech Tagger]
    K --> L[Annotator that generates chunks of any kind as specified by the chunker model and the chunk creator]
    L --> M[Default fast dictionary lookup]
    M --> N[Adds Semantic Roles Relations]
