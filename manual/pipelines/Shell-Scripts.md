> [!IMPORTANT]
> Shell scripts are included in the `bin/` directory of a **cTAKES installation**.  
> These scripts can **ONLY** be run in a cTAKES installation.  
> They **cannot** be used within a source code project.

### [Linux / Mac shell scripts](#Linux-Mac-shell-scripts)  
- [Download the cTAKES NER Dictionary](#getumlsdictionarysh)
- **[Run the Default Clinical Pipeline](#runclinicalpipelinesh)**
- **[Run a Pipeline](#runpiperfilesh)**
- **[Start a Pipeline Runner GUI](#runpiperguish)**
- [Create a Custom NER Dictionary](#rundictionarycreatorsh)
- [Create a Pipeline *(experimental)*](#runpipercreatorsh)

### [Windows batch shell scripts](#Windows-batch-shell-scripts)  
- [Download the cTAKES NER Dictionary](#getumlsdictionarybat)
- **[Run the Default Clinical Pipeline](#runclinicalpipelinebat)**
- **[Run a Pipeline](#runpiperfilebat)**
- **[Start a Pipeline Runner GUI](#runpiperguibat)**
- [Create a Custom NER Dictionary](#rundictionarycreatorbat)
- [Create a Pipeline *(experimental)*](#runpipercreatorbat)

---
## Linux Mac shell scripts


<details name="linux">
<summary>

### getUmlsDictionary.sh

</summary>

Starts a GUI to fetch the cTAKES umls (snomed, rxnorm) dictionary.  
A binary build of cTAKES does not include the cTAKES default dictionary lookup (NER) database. 
This script will start the [cTAKES UMLS Package Fetcher GUI](cTAKES-UMLS-Package-Fetcher) that allows one-click download and installation of the dictionary database.  

``` sh
#!/bin/sh

#   Starts a simple GUI to fetch the cTAKES umls (snomed, rxnorm) dictionary.
# Requires Java 17

# Sets up environment for cTAKES
. ${HOME}/setenv.sh

cd $CTAKES_HOME

java -cp "$CLASS_PATH" -Xms512M -Xmx3g $DICT_DOWNLOADER "$@"
```
</details>


### runClinicalPipeline.sh
<details name="linux">
<summary>Runs the default clinical pipeline with provided parameters.  
</summary>

This script runs the [default clinical pipeline](Introduction-to-Pipelines#Default-Clinical-Pipeline) only.  
To run any other pipeline, use the runPiperFile script.  

Required parameters are:  
-i , --inputDir {inputDirectory}  
-o , --outputDir {outputDirectory}  
--key {umlsKey}  
Optional standard parameters are:  
-s , --subDir {subDirectory}  (for i/o)  
--xmiOut {xmiOutputDirectory} (if different from -o)  
-l , --lookupXml {dictionaryConfigFile} (fast only)  
-? , --help  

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
. ${HOME}/setenv.sh

cd $CTAKES_HOME

java -cp "$CLASS_PATH" -Xms512M -Xmx3g $PIPE_RUNNER -p $FAST_PIPER "$@"
```
</details>


### runPiperFile.sh
<details name="linux">
<summary>Runs the pipeline in the piper file specified by -p {piperfile} with provided parameters.  
</summary>

This script runs any pipeline defined in a [piper file](Piper-Files).
To run the [default clinical pipeline](Introduction-to-Pipelines#Default-Clinical-Pipeline), use the runClinicalPipeline script.  

Standard parameters are:  
-i , --inputDir {inputDirectory}  
-o , --outputDir {outputDirectory}  
-s , --subDir {subDirectory}  (for i/o)  
--xmiOut {xmiOutputDirectory} (if different from -o)  
-l , --lookupXml {dictionaryConfigFile} (fast only)  
--key {umlsKey}  
-? , --help  
Other parameters may be declared in the piper file using the cli command:  
cli {parameterName}={singleCharacter}  
For instance, for declaration of ParagraphAnnotator path to regex file optional parameter PARAGRAPH_TYPES_PATH,  
in the custom piper file add the line:  
cli PARAGRAPH_TYPES_PATH=t  
and when executing this script use:  
runPiperFile -p path/to/my/custom.piper -t path/to/my/custom.bsv  ...  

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
. ${HOME}/setenv.sh

cd $CTAKES_HOME

java -cp "$CLASS_PATH" -Xms512M -Xmx3g $PIPE_RUNNER "$@"
```
</details>


### runPiperGUI.sh
<details name="linux">
<summary>Starts the Piper File Submitter GUI that can run a pipeline.  
</summary>

See: [Piper File Submitter GUI](Piper-File-Submitter).  

``` sh
#!/bin/sh

#   Starts a GUI that can run a pipeline.
# Requires Java 17

# Sets up environment for cTAKES
. ${HOME}/setenv.sh

cd $CTAKES_HOME

java -cp "$CLASS_PATH" -Xms512M -Xmx3g $PIPE_RUNNER_GUI "$@"
```
</details>


### runDictionaryCreator.sh
<details name="linux">
<summary>Starts a GUI that can facilitate creation of a dictionary.  
</summary>

The dictionary created by the [Dictionary Creator GUI](Dictionary-Creator) contains SQL that can be used by the  
[ctakes-dictionary-lookup-fast](ctakes-dictionary-lookup-fast) module.

``` sh
#!/bin/sh

#
#   Starts a GUI that can facilitate creation of a dictionary.
#   The created dictionary contains SQL that can be used by the
#   [ctakes-dictionary-lookup-fast](ctakes-dictionary-lookup-fast) module.
# Requires Java 17

# Sets up environment for cTAKES
. ${HOME}/setenv.sh

cd $CTAKES_HOME

java -cp "$CLASS_PATH" -Xms512M -Xmx3g org.apache.ctakes.gui.dictionary.DictionaryCreator
```
</details>


### runPiperCreator.sh
<details name="linux">
<summary>Starts a GUI that can facilitate creation of a pipeline.  
</summary>

> [!NOTE]
> The [Simple Pipeline Fabricator](Simple-Pipeline-Fabricator) GUI is experimental.  It is fully functional but has known bugs.

``` sh
#!/bin/sh


#    Starts a GUI that can facilitate creation of a pipeline.
# Requires Java 17

# Sets up environment for cTAKES
. ${HOME}/setenv.sh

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


### runPiperSubmitter.sh
<details name="linux">
<summary>Starts a GUI that can run a pipeline.  
</summary>

> [!NOTE]
> This script has been deprecated. It is identical to the runPiperGUI script and will be removed in the future.  

``` sh
#!/bin/sh

#   Starts a GUI that can run a pipeline.
#   Deprecated: Identical to the runPiperGUI script.
# Requires Java 17

# Sets up environment for cTAKES
. ${HOME}/setenv.sh

cd $CTAKES_HOME

java -cp "$CLASS_PATH" -Xms512M -Xmx3g $PIPE_RUNNER_GUI "$@"
```
</details>


### setenv.sh
<details name="linux">
<summary>Sets up the standard environment for cTAKES.
</summary>

This script is called by cTAKES run scripts.  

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



### ytexweb.sh
<details name="linux">
<summary>Runs a local instance of the ytex web app.</summary>

> [!NOTE]
> This is an old application and not maintained.

``` sh
#! /bin/sh

# simple script to start jetty with the desc/ctakes-ytex-web web app
# Requires Java 17
#
# Sets up environment for cTAKES
. ${HOME}/setenv.sh

java -cp "${CLASSPATH}" -XX:MaxPermSize=128m -Xmx512m org.eclipse.jetty.runner.Runner ${CTAKES_HOME}/desc/ctakes-ytex-web
```
</details>



---
## Windows batch shell scripts

### getUmlsDictionary.bat
<details name="windows">
<summary>Starts a GUI to fetch the cTAKES umls (snomed, rxnorm) dictionary.  
</summary>

A binary build of cTAKES does not include the cTAKES default dictionary lookup (NER) database. 
This script will start the [cTAKES UMLS Package Fetcher GUI](cTAKES-UMLS-Package-Fetcher) that allows one-click download and installation of the dictionary database.  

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


### runClinicalPipeline.bat
<details name="windows">
<summary>Runs the default clinical pipeline with provided parameters.  
</summary>

This script runs the [default clinical pipeline](Introduction-to-Pipelines#Default-Clinical-Pipeline) only.  
To run any other pipeline, use the runPiperFile script.  

Required parameters are:  
-i , --inputDir {inputDirectory}  
-o , --outputDir {outputDirectory}  
--key {umlsKey}  
Optional standard parameters are:  
-s , --subDir {subDirectory}  (for i/o)  
--xmiOut {xmiOutputDirectory} (if different from -o)  
-l , --lookupXml {dictionaryConfigFile} (fast only)  
-? , --help  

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


### runPiperFile.bat
<details name="windows">
<summary>Runs the pipeline in the piper file specified by -p {piperfile} with provided parameters.  
</summary>

This script runs any pipeline defined in a [piper file](Piper-Files).
To run the [default clinical pipeline](Introduction-to-Pipelines#Default-Clinical-Pipeline), use the runClinicalPipeline script.  

Standard parameters are:  
-i , --inputDir {inputDirectory}  
-o , --outputDir {outputDirectory}  
-s , --subDir {subDirectory}  (for i/o)  
--xmiOut {xmiOutputDirectory} (if different from -o)  
-l , --lookupXml {dictionaryConfigFile} (fast only)  
--key {umlsKey}  
-? , --help  
Other parameters may be declared in the piper file using the cli command:  
cli {parameterName}={singleCharacter}  
For instance, for declaration of ParagraphAnnotator path to regex file optional parameter PARAGRAPH_TYPES_PATH,  
in the custom piper file add the line:  
cli PARAGRAPH_TYPES_PATH=t  
and when executing this script use:  
runPiperFile -p path/to/my/custom.piper -t path/to/my/custom.bsv  ...  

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


### runPiperGUI.bat
<details name="windows">
<summary>Starts the Piper File Submitter GUI that can run a pipeline.  
</summary>

See: [Piper File Submitter GUI](Piper-File-Submitter).  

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


### runDictionaryCreator.bat
<details name="windows">
<summary>Starts a GUI that can facilitate creation of a dictionary.  
</summary>

The dictionary created by the [Dictionary Creator GUI](Dictionary-Creator) contains SQL that can be used by the  
[ctakes-dictionary-lookup-fast](ctakes-dictionary-lookup-fast) module.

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


### runPiperCreator.bat
<details name="windows">
<summary>Starts a GUI that can facilitate creation of a pipeline.  
</summary>

> [!NOTE]
> The [Simple Pipeline Fabricator](Simple-Pipeline-Fabricator) GUI is experimental.  It is fully functional but has known bugs.

> [!NOTE]
> This GUI is experimental.  It is fully functional but has known bugs.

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


### runPiperSubmitter.bat
<details name="windows">
<summary>Starts a GUI that can run a pipeline.  
</summary>

> [!NOTE]
> This script has been deprecated. It is identical to the runPiperGUI script and will be removed in the future.

``` bat
@ECHO OFF

::   Starts a GUI that can run a pipeline.
::   Deprecated: Identical to the runPiperGUI script.
:: Requires Java 17

:: The setenv script sets up the environment needed by cTAKES.
@call %~sdp0\setenv.bat

cd %CTAKES_HOME%

java -cp "%CLASS_PATH%" -Xms512M -Xmx3g %PIPE_RUNNER_GUI% %*

cd %CURRENT_DIR%

:end
```
</details>


### setenv.bat
<details name="windows">
<summary>Sets up the standard environment for cTAKES.  
</summary>

This script is called by cTAKES run scripts.  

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


### ytexweb.bat
<details name="windows">
<summary>Runs a local instance of the ytex web app.</summary>

> [!NOTE]
> This is an old application and not maintained.

``` bat
@rem simple script to start jetty with the desc\ctakes-ytex-web web app
@rem YOU MUST use a Java, not JRE.
@rem typical windows Paths include the JRE, not the JDK
@rem do one of the following:
@rem * change java in this script to the full path of java from the JDK
@rem * or modify setenv.bat to put the JDK bin directory at the beginning of the path
@rem * or modify the PATH system environment variable and put the JDK bin directory at the beginning
@setlocal
@call %~dp0setenv.bat
@REM java -cp "%CLASSPATH%" -Dlog4j.configuration="file:\%CTAKES_HOME%\config\log4j.xml" -XX:MaxPermSize=128m -Xmx512m org.eclipse.jetty.runner.Runner "%CTAKES_HOME%\desc\ctakes-ytex-web"
java -cp "%CLASSPATH%" -XX:MaxPermSize=128m -Xmx512m org.eclipse.jetty.runner.Runner "%CTAKES_HOME%\desc\ctakes-ytex-web"
@endlocal
```
</details>


---
