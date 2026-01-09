## `package org.apache.ctakes.core.util.doc`

Licensed to the Apache Software Foundation (ASF) under one or more contributor license agreements. See the NOTICE file distributed with this work for additional information regarding copyright ownership. The ASF licenses this file to you under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the License. You may obtain a copy of the License at

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.

## `final public class DocIdUtil`

Utility class for fetching document id

## `public static String getDocumentID( final JCas jcas )`

Check the jcas for a document id. Unlike {@link #getDeepDocumentId(JCas)}, this method does not progress into deeper jcas layers/views.

* **Parameters:** `jcas` — ye olde ...
* **Returns:** the document id contained in the type "DocumentID" or {@link #NO_DOCUMENT_ID}

## `static public String getDeepDocumentId( final JCas startingJcas )`

Gets the document Id by progressing through 3 layers until an Id is found: starting JCas, Initial View, Plaintext View

* **Parameters:** `startingJcas` — initial JCas to start the checking
* **Returns:** Document Id from the starting JCas, the Initial View, the Plaintext View, or {@link #NO_DOCUMENT_ID}

## `static public String getDocumentIdForFile( final JCas jcas )`

Create a unique id for the document that can be used for an output filename or url. Will be the source document file name if possible, otherwise the first 10 characters of the text plus text hashcode, or "Unknown_" and the current millis if there is no text. Non-alphanumeric characters are replaced with '_'.

* **Parameters:** `jcas` — -
* **Returns:** an ok document id

## `static private String createDocumentId( final JCas jCas )`

* **Parameters:** `jCas` — -
* **Returns:** {@link #NO_DOCUMENT_ID} plus an index based upon the number of documents without IDs fetched with this class.

  This may lead to documents having ids indexed out of order with respect to the order in which they were run.

## `public static String getDocumentIdPrefix( final JCas jcas )`

Check the jcas for a document id prefix. Unlike {@link #getDeepDocumentId(JCas)}, this method does not progress into deeper jcas layers/views.

* **Parameters:** `jcas` — ye olde ...
* **Returns:** the document id prefix contained in the type "DocumentIdPrefix" or {@link #NO_DOCUMENT_ID}