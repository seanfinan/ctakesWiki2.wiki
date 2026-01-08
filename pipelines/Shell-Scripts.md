> [!IMPORTANT]
> Shell scripts are included in the `bin/` directory of a **cTAKES installation**.  
> These scripts can **ONLY** be run in a cTAKES installation.  
> They **cannot** be used within a source code project.

- [Download the cTAKES NER Dictionary](#download-the-ctakes-ner-dictionary)
- **[Run the Default Clinical Pipeline](#run-the-default-clinical-pipeline)**
- **[Run any Pipeline](#run-any-pipeline)**
- **[Start a Pipeline Runner GUI](#start-a-pipeline-runner-gui)**
- [Create a Custom NER Dictionary](#create-a-custom-ner-dictionary)
- [Create a Custom Pipeline *(experimental)*](#create-a-custom-pipeline)
- [Configure the cTAKES Environment](#configure-the-ctakes-environment)

---


### Download the cTAKES NER Dictionary
Starts a GUI to fetch the cTAKES umls (snomed, rxnorm) dictionary.  
A binary build of cTAKES does not include the cTAKES default dictionary lookup (NER) database.
This script will start the [cTAKES UMLS Package Fetcher GUI](cTAKES-UMLS-Package-Fetcher) that allows one-click download and installation of the dictionary database.

<details name="getUmlsDictionary">
<summary>Linux : getUmlsDictionary.sh</summary>

``` sh
#!/bin/sh

#   Starts a simple GUI to fetch the cTAKES umls (snomed, rxnorm) dictionary.
# Requires Java 17

# Sets up environment for cTAKES
. "$(dirname "$0")/setenv.sh"

cd $CTAKES_HOME

java -cp "$CLASS_PATH" -Xms512M -Xmx3g $DICT_DOWNLOADER "$@"
```
</details>

<details name="getUmlsDictionary">
<summary>Windows : getUmlsDictionary.bat</summary>

``` bat
@ECHO OFF

::   Starts a simple GUI to fetch the cTAKES umls (snomed, rxnorm) dictionary.
:: Requires Java 17

:: The setenv script sets up the environment needed by cTAKES.
@call %~sdp0\setenv.bat

cd %CTAKES_HOME%

java -cp "%CLASS_PATH%" %LOG4J_PARM% -Xms512M -Xmx3g %DICT_DOWNLOADER% %*

cd %CURRENT_DIR%

:end
```
</details>

<br>

### Run the Default Clinical Pipeline
This script runs the [default clinical pipeline](Introduction-to-Pipelines#Default-Clinical-Pipeline) only.  
To run any other pipeline, use the [runPiperFile](#run-any-pipeline) script.

Required parameters are:  
-i , --inputDir {inputDirectory}  
-o , --outputDir {outputDirectory}  
--key {umlsKey}  
Optional standard parameters are:  
-s , --subDir {subDirectory}  (for i/o)  
--xmiOut {xmiOutputDirectory} (if different from -o)  
-l , --lookupXml {dictionaryConfigFile} (fast only)  
-? , --help

<details name="runClinicalPipeline">
<summary>Linux : runClinicalPipeline.sh</summary>

``` sh
#!/bin/sh

#   Runs the default clinical pipeline with provided parameters.
#   Required parameters are:
#   -i , --inputDir {inputDirectory}
#   -o , --outputDir {outputDirectory}
#   --key {umlsKey}

#   Optional standard parameters are:
#   -s , --subDir {subDirectory}  (for i/o)
#   --xmiOut {xmiOutputDirectory} (if different from -o)
#   -l , --lookupXml {dictionaryConfigFile} (fast only)
#   -? , --help
# Requires Java 17

# Sets up environment for cTAKES
. "$(dirname "$0")/setenv.sh"

cd $CTAKES_HOME

java -cp "$CLASS_PATH" -Xms512M -Xmx3g $PIPE_RUNNER -p $FAST_PIPER "$@"
```
</details>

<details name="runClinicalPipeline">
<summary>Windows : runClinicalPipeline.bat</summary>

``` bat
@ECHO OFF

::   Runs the default clinical pipeline with provided parameters.
::   Required parameters are:
::   -i , --inputDir {inputDirectory}
::   -o , --outputDir {outputDirectory}
::   --key {umlsKey}

::   Optional standard parameters are:
::   -s , --subDir {subDirectory}  (for i/o)
::   --xmiOut {xmiOutputDirectory} (if different from -o)
::   -l , --lookupXml {dictionaryConfigFile} (fast only)
::   -? , --help
:: Requires Java 17

:: The setenv script sets up the environment needed by cTAKES.
@call %~sdp0\setenv.bat

cd %CTAKES_HOME%

java -cp "%CLASS_PATH%" -Xms512M -Xmx3g %PIPE_RUNNER% -p %FAST_PIPER% %*

cd %CURRENT_DIR%

:end
```
</details>

<br>

### Run any Pipeline
Runs any pipeline defined in a [piper file](Piper-Files), specified by -p {piperfile} with provided parameters.
To run the [default clinical pipeline](Introduction-to-Pipelines#Default-Clinical-Pipeline), 
use the [runClinicalPipeline](#run-the-default-clinical-pipeline) script.

Standard parameters are:  
-i , --inputDir {inputDirectory}  
-o , --outputDir {outputDirectory}  
-s , --subDir {subDirectory}  (for i/o)  
--xmiOut {xmiOutputDirectory} (if different from -o)  
-l , --lookupXml {dictionaryConfigFile} (fast only)  
--key {umlsKey}  
-? , --help  

Other parameters may be declared in the piper file using the cli command. 
See [Piper Commands, Allowing Command Line Specification](piper-commands#cli).

<details name="runPiperFile">
<summary>Linux : runPiperFile.sh</summary>

``` sh
#!/bin/sh

#   Runs the pipeline in the piper file specified by -p {piperfile} with provided parameters.
#   Standard parameters are:
#     -i , --inputDir {inputDirectory}
#     -o , --outputDir {outputDirectory}
#     -s , --subDir {subDirectory}  (for i/o)
#     --xmiOut {xmiOutputDirectory} (if different from -o)
#     -l , --lookupXml {dictionaryConfigFile} (fast only)
#     --key {umlsKey}
#     -? , --help
#
#   Other parameters may be declared in the piper file using the cli command:
#     cli {parameterName}={singleCharacter}
#   For instance, for declaration of ParagraphAnnotator path to regex file optional parameter PARAGRAPH_TYPES_PATH,
#   in the custom piper file add the line:
#     cli PARAGRAPH_TYPES_PATH=t
#   and when executing this script use:
#      runPiperFile -p path/to/my/custom.piper -t path/to/my/custom.bsv  ...
# Requires Java 17

# Sets up environment for cTAKES
. "$(dirname "$0")/setenv.sh"

cd $CTAKES_HOME

java -cp "$CLASS_PATH" -Xms512M -Xmx3g $PIPE_RUNNER "$@"
```
</details>

<details name="runPiperFile">
<summary>Windows : runPiperFile.bat</summary>

``` bat
@ECHO OFF

::   Runs the pipeline in the piper file specified by -p {piperfile} with provided parameters.
::   Standard parameters are:
::   -i , --inputDir {inputDirectory}
::   -o , --outputDir {outputDirectory}
::   -s , --subDir {subDirectory}  (for i/o)
::   --xmiOut {xmiOutputDirectory} (if different from -o)
::   -l , --lookupXml {dictionaryConfigFile} (fast only)
::   --key {umlsKey}
::   -? , --help

::   Other parameters may be declared in the piper file using the cli command:
::     cli {parameterName}={singleCharacter}
::   For instance, for declaration of ParagraphAnnotator path to regex file optional parameter PARAGRAPH_TYPES_PATH,
::   in the custom piper file add the line:
::     cli PARAGRAPH_TYPES_PATH=t
::   and when executing this script use:
::      runPiperFile -p path/to/my/custom.piper -t path/to/my/custom.bsv  ...
:: Requires Java 17

:: The setenv script sets up the environment needed by cTAKES.
@call %~sdp0\setenv.bat

cd %CTAKES_HOME%

java -cp "%CLASS_PATH%" -Xms512M -Xmx3g %PIPE_RUNNER% %*

cd %CURRENT_DIR%

:end
```
</details>

<br>

### Start a Pipeline Runner GUI

<details name="runPiperGUI">
<summary>Linux : runPiperGUI.sh</summary>

Starts the [Piper File Submitter GUI](Piper-File-Submitter), which can run any pipeline defined in a [piper file](Piper-Files).  

``` sh
#!/bin/sh

#   Starts a GUI that can run a pipeline.
# Requires Java 17

# Sets up environment for cTAKES
. "$(dirname "$0")/setenv.sh"

cd $CTAKES_HOME

java -cp "$CLASS_PATH" -Xms512M -Xmx3g $PIPE_RUNNER_GUI "$@"
```
</details>

<details name="runPiperGUI">
<summary>Windows : runPiperGUI.bat</summary>

``` bat
@ECHO OFF

::   Starts a GUI that can run a pipeline.
:: Requires Java 17

:: The setenv script sets up the environment needed by cTAKES.
@call %~sdp0\setenv.bat

cd %CTAKES_HOME%

java -cp "%CLASS_PATH%" -Xms512M -Xmx3g %PIPE_RUNNER_GUI% %*

cd %CURRENT_DIR%

:end
```
</details>

<br>

### Create a Custom NER Dictionary
Starts the [Dictionary Creator GUI](Dictionary-Creator), which can facilitate creation of a dictionary.  
The dictionary created by the [Dictionary Creator GUI](Dictionary-Creator) contains SQL that can be used by the  
[ctakes-dictionary-lookup-fast](ctakes-dictionary-lookup-fast) module.

<details name="runDictionaryCreator">
<summary>Linux : runDictionaryCreator.sh</summary>

``` sh
#!/bin/sh

#
#   Starts a GUI that can facilitate creation of a dictionary.
#   The created dictionary contains SQL that can be used by the
#   [ctakes-dictionary-lookup-fast](ctakes-dictionary-lookup-fast) module.
# Requires Java 17

# Sets up environment for cTAKES
. "$(dirname "$0")/setenv.sh"

cd $CTAKES_HOME

java -cp "$CLASS_PATH" -Xms512M -Xmx3g org.apache.ctakes.gui.dictionary.DictionaryCreator
```
</details>

<details name="runDictionaryCreator">
<summary>Windows : runDictionaryCreator.bat</summary>

``` bat
::   Starts a GUI that can facilitate creation of a dictionary.
::   The created dictionary contains SQL that can be used by the
::   [ctakes-dictionary-lookup-fast](ctakes-dictionary-lookup-fast) module.
:: Requires Java 17

:: The setenv script sets up the environment needed by cTAKES.
@call %~sdp0\setenv.bat

cd %CTAKES_HOME%

java  -cp "%CLASS_PATH%"  -Xms512M -Xmx3g  org.apache.ctakes.gui.dictionary.DictionaryCreator
  
cd %CURRENT_DIR%
:end
```
</details>

<br>

### Create a Custom Pipeline
Starts the [Simple Pipeline Fabricator GUI](Simple-Pipeline-Fabricator), which can facilitate creation of a pipeline.
> [!NOTE]
> The [Simple Pipeline Fabricator](Simple-Pipeline-Fabricator) GUI is experimental.  It is fully functional but has known bugs.

<details name="runPiperCreator">
<summary>Linux : runPiperCreator.sh</summary>

``` sh
#!/bin/sh

#    Starts a GUI that can facilitate creation of a pipeline.
# Requires Java 17

# Sets up environment for cTAKES
. "$(dirname "$0")/setenv.sh"

ALL_IMPL=""
if [ "$1" = "-a" ]; then
  ALL_IMPL="-Dctakes.gui.all-impls=XX"
elif [ "$1" = "-h" ]; then
  echo "Adding -h will also add unofficial components"
  exit
fi

cd $CTAKES_HOME

java -cp "$CLASS_PATH" $ALL_IMPL -Xms512M -Xmx3g org.apache.ctakes.gui.pipeline.PiperCreator
```
</details>

<details name="runPiperCreator">
<summary>Windows : runPiperCreator.bat</summary>

``` bat
::    Starts a GUI that can facilitate creation of a pipeline.
:: Requires Java 17

:: The setenv script sets up the environment needed by cTAKES.
@call %~sdp0\setenv.bat

cd %CTAKES_HOME%

java  -cp "%CLASS_PATH%"  %ALL_IMPL% -Xms512M -Xmx3g  org.apache.ctakes.gui.pipeline.PiperCreator
  
cd %CURRENT_DIR%
:end
```
</details>

<br>

### Configure the cTAKES Environment
Sets up the standard environment for cTAKES.  This script is called by scripts described above.
<details name="setenv">
<summary>Linux : setenv.sh</summary>

``` sh
#!/bin/sh

#   Sets up the standard environment for cTAKES.
#   This script is called by cTAKES run scripts.
# Requires Java 17

PRG="$0"
while [ -h "$PRG" ]; do
  ls=`ls -ld "$PRG"`
  link=`expr "$ls" : '.*-> \(.*\)$'`
  if expr "$link" : '/.*' > /dev/null; then
    PRG="$link"
  else
    PRG=`dirname "$PRG"`/"$link"
  fi
done
PRGDIR=`dirname "$PRG"`

# Only set CTAKES_HOME if not already set
[ -z "$CTAKES_HOME" ] && CTAKES_HOME=`cd "$PRGDIR/.." >/dev/null; pwd`

CLASS_PATH=$CTAKES_HOME/desc/:$CTAKES_HOME/resources/:$CTAKES_HOME/config/*:$CTAKES_HOME/lib/*
#LOG4J2_PARM=-Dlog4j.configuration=file:$CTAKES_HOME/config/log4j2.xml
PIPE_RUNNER=org.apache.ctakes.core.pipeline.PiperFileRunner
PIPE_RUNNER_GUI=org.apache.ctakes.gui.pipeline.PiperRunnerGui
DICT_DOWNLOADER=org.apache.ctakes.gui.dictionary.DictionaryDownloader

FAST_PIPER=resources/org/apache/ctakes/clinical/pipeline/DefaultFastPipeline.piper
```
</details>

<details name="setenv">
<summary>Windows : setenv.bat</summary>

``` bat
@ECHO OFF

::   Sets up the standard environment for cTAKES.
::   This script is called by cTAKES run scripts.
:: Requires Java 17

:: Guess CTAKES_HOME if not defined
set CURRENT_DIR=%cd%
if not "%CTAKES_HOME%" == "" goto gotHome
set CTAKES_HOME=%CURRENT_DIR%
if exist "%CTAKES_HOME%\bin\runClinicalPipeline.bat" goto okHome
cd ..
set CTAKES_HOME=%cd%

:gotHome
if exist "%CTAKES_HOME%\bin\runClinicalPipeline.bat" goto okHome
echo The CTAKES_HOME environment variable is not defined correctly
echo This environment variable is needed to run this program
goto end

:okHome
@set PATH=%PATH%;%CTAKES_HOME%\lib\auth\x64
@REM use JAVA_HOME if set
if exist "%JAVA_HOME%\bin\java.exe" set PATH=%JAVA_HOME%\bin;%PATH%

set CLASS_PATH=%CTAKES_HOME%\desc\;%CTAKES_HOME%\resources\;%CTAKES_HOME%\config\*;%CTAKES_HOME%\lib\*
REM set LOG4J_PARM=-Dlog4j.configuration="file:\%CTAKES_HOME%\config\log4j.xml"
set PIPE_RUNNER=org.apache.ctakes.core.pipeline.PiperFileRunner
set PIPE_RUNNER_GUI=org.apache.ctakes.gui.pipeline.PiperRunnerGui
set DICT_DOWNLOADER=org.apache.ctakes.gui.dictionary.DictionaryDownloader

set FAST_PIPER=resources\org\apache\ctakes\clinical\pipeline\DefaultFastPipeline.piper
```
</details>

---
