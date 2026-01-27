## `@SuppressWarnings( "unchecked" ) final public class PiperFileReader`

Creates a pipeline (PipelineBuilder) from specifications in a flat plaintext file.



There are several basic commands: package <i>user_package_name</i> load <i>path_to_another_pipeline_file</i> set <i>ae_parameter_name=ae_parameter_value e_parameter_name=ae_parameter_value</i> ... cli <i>ae_parameter_name=cli_parameter_char e_parameter_name=cli_parameter_char</i> ... reader <i>collection_reader_class_name</i> readFiles <i>input_directory</i> <i>input_directory</i> can be empty if {@link org.apache.ctakes.core.config.ConfigParameterConstants#PARAM_INPUTDIR} ("InputDirectory") was specified add <i>ae_or_cc_class_name ae_parameter_name=ae_parameter_value e_parameter_name<=ae_parameter_value</i> ... addLogged <i>ae_or_cc_class_name ae_parameter_name=ae_parameter_value e_parameter_name=ae_parameter_value</i> ... addDescription <i>ae_or_cc_class_name</i> addLast <i>ae_or_cc_class_name</i> collectCuis collectEntities writeXmis <i>output_directory</i> <i>output_directory</i> can be empty if ("OutputDirectory") was specified // and # and ! may be used to mark line comments

class names must be fully-specified with package unless they are in standard ctakes cr ae or cc packages, or in a package specified by an earlier package command.

* **Author:** SPF , chip-nlp
* **Version:** %I%
* **Since:** 10/10/2016
<BR><BR>

### `public PiperFileReader()`

Create and empty PipelineReader
<BR><BR>

### `public PiperFileReader( final String filePath ) throws UIMAException`

Create a PipelineReader and load a file with command parameter pairs for building a pipeline

* **Parameters:**
    * `filePath`  path to the pipeline command file
* **Exceptions:**
  * `UIMAException`  if the pipeline cannot be loaded
<BR><BR>

### `public PiperFileReader( final String filePath, final CliOptionals cliOptionals ) throws UIMAException`

Create a PipelineReader and load a file with command parameter pairs for building a pipeline

* **Parameters:**
    * `filePath`  path to the pipeline command file
    * `cliOptionals`  command line options pre-defined
* **Exceptions:**
  * `UIMAException`  if the pipeline cannot be loaded
<BR><BR>

### `public boolean loadPipelineFile( final String filePath ) throws UIMAException`

Load a file with command parameter pairs for building a pipeline

* **Parameters:**
    * `filePath`  path to the pipeline command file
<BR><BR>

### `public PipelineBuilder getBuilder()`

* **Returns:** the PipelineBuilder with its current state set by this PipelineReader
<BR><BR>

### `private boolean addToPipeline( final String command, final String parameter ) throws UIMAException`

* **Parameters:**
    * `command`  specified by first word in the file line
    * `parameter`  specified by second word in the file line
* **Returns:** true if the command and parameters are valid
* **Exceptions:**
  * `UIMAException`  if the command could not be executed
<BR><BR>

### `public InputStream getPiperStream( final String filePath )`

* **Parameters:**
    * `filePath`  fully-specified or simple path of a piper file
* **Returns:** discovered path for the piper file
<BR><BR>

### `static private boolean hasParameters( final String text )`

* **Parameters:**
    * `text`  -
* **Returns:** true if there is more than one word in the text
<BR><BR>

### `static private String[] splitFromParameters( final String text )`

* **Parameters:**
    * `text`  text with more than one word
* **Returns:** an array of two strings, [0]= the first word, [1]= the remaining words separated by spaces
<BR><BR>

### `static private Object[] splitParameters( final String text )`

* **Parameters:**
    * `text`  -
* **Returns:** array created by splitting text ' ' and then at '=' characters
<BR><BR>

### `private Object[] getCliParameters( final String text )`

* **Parameters:**
    * `text`  -
* **Returns:** array created by splitting text ' ' and then at '=' characters
<BR><BR>

### `static private Collection<String> getViewSpecs( final String text )`

* **Parameters:**
    * `text`  -
* **Returns:** any specifications of views
<BR><BR>

### `static private String removeViewSpecs( final String text, final Collection<String> viewSpecs )`

* **Parameters:**
    * `text`  -
    * `viewSpecs`  -
* **Returns:** the text with all viewSpec texts removed
<BR><BR>

### `static private Collection<String> getViews( final Collection<String> viewSpecs )`

* **Parameters:**
    * `viewSpecs`  -
* **Returns:** views listed in view specs
<BR><BR>

### `static private Object attemptParseInt( final String value )`

Since uimafit parameter values can be integers, check for an integer value

* **Parameters:**
    * `value`  String value parsed from file
* **Returns:** the value as an Integer, or the original String if an Integer could not be resolved
<BR><BR>

### `static private Object attemptParseBoolean( final String value )`

Since uimafit parameter values can be boolean, check for a boolean value

* **Parameters:**
    * `value`  String value parsed from file
* **Returns:** the value as a Boolean, or the original String if it is not "true" or "false", case insensitive
<BR><BR>

### `static private boolean isCommaArray( final String value )`

* **Parameters:**
    * `value`  String value parsed from file
* **Returns:** true if there are any comma characters in the value, denoting an array
<BR><BR>

### `static private Object attemptParseArray( final String value )`

* **Parameters:**
    * `value`  String value parsed from file
* **Returns:** an array of String