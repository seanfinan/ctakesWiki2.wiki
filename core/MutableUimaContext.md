## `final public class MutableUimaContext implements UimaContext`

While unconventional, it is occasionally useful to easily add or change configuration parameters in a uima context.

* **Author:** SPF , chip-nlp
* **Version:** %I%
* **Since:** 10/5/2018
<BR><BR>

### `public MutableUimaContext( final UimaContext uimaContext )`

* **Parameters:**
    * `uimaContext`  a uimacontext upon which to build.
<BR><BR>

### `public void setConfigParameter( final String name, final Object value )`

Add a configuration parameter to the default parameter group.

* **Parameters:**
    * `name`  name of parameter
    * `value`  value of parameter
<BR><BR>

### `public void setConfigParameter( final String groupName, final String name, final Object value )`

Add a configuration parameter to the given parameter group.

* **Parameters:**
    * `groupName`  name of the parameter group
    * `name`  name of parameter
    * `value`  value of parameter
<BR><BR>

### `@Override public Object getConfigParameterValue( final String name )`

`{@inheritDoc}`
<BR><BR>

### `@Override public Object getConfigParameterValue( final String groupName, final String name )`

`{@inheritDoc}`
<BR><BR>

### `@Override public String[] getConfigurationGroupNames()`

`{@inheritDoc}`
<BR><BR>

### `@Override public String[] getConfigParameterNames( final String groupName )`

`{@inheritDoc}`
<BR><BR>

### `@Override public String[] getConfigParameterNames()`

`{@inheritDoc}`
<BR><BR>

### `@Override public String getSharedSettingValue( final String name ) throws ResourceConfigurationException`

`{@inheritDoc}`
<BR><BR>

### `@Override public String[] getSharedSettingArray( final String name ) throws ResourceConfigurationException`

`{@inheritDoc}`
<BR><BR>

### `@Override public String[] getSharedSettingNames()`

`{@inheritDoc}`
<BR><BR>

### `@Override public Settings getExternalOverrides()`

`{@inheritDoc}`
<BR><BR>

### `@Override public org.apache.uima.util.Logger getLogger()`

`{@inheritDoc}`
<BR><BR>

### `@Override public InstrumentationFacility getInstrumentationFacility()`

`{@inheritDoc}`
<BR><BR>

### `@Override public URL getResourceURL( final String name ) throws ResourceAccessException`

`{@inheritDoc}`
<BR><BR>

### `@Override public URI getResourceURI( final String name ) throws ResourceAccessException`

`{@inheritDoc}`
<BR><BR>

### `@Override public String getResourceFilePath( final String name ) throws ResourceAccessException`

`{@inheritDoc}`
<BR><BR>

### `@Override public InputStream getResourceAsStream( final String name ) throws ResourceAccessException`

`{@inheritDoc}`
<BR><BR>

### `@Override public Object getResourceObject( final String name ) throws ResourceAccessException`

`{@inheritDoc}`
<BR><BR>

### `@Override public URL getResourceURL( final String name, String[] params ) throws ResourceAccessException`

`{@inheritDoc}`
<BR><BR>

### `@Override public URI getResourceURI( final String name, String[] params ) throws ResourceAccessException`

`{@inheritDoc}`
<BR><BR>

### `@Override public String getResourceFilePath( final String name, String[] params ) throws ResourceAccessException`

`{@inheritDoc}`
<BR><BR>

### `@Override public InputStream getResourceAsStream( final String name, String[] params ) throws ResourceAccessException`

`{@inheritDoc}`
<BR><BR>

### `@Override public Object getResourceObject( final String name, String[] params ) throws ResourceAccessException`

`{@inheritDoc}`
<BR><BR>

### `@Override public String getDataPath()`

`{@inheritDoc}`
<BR><BR>

### `@Override public Session getSession()`

`{@inheritDoc}`
<BR><BR>

### `@Override @Deprecated public SofaID mapToSofaID( final String var1 )`

`{@inheritDoc}`

* **Deprecated**
<BR><BR>

### `@Override public String mapSofaIDToComponentSofaName( final String var1 )`

`{@inheritDoc}`
<BR><BR>

### `@Override @Deprecated public SofaID[] getSofaMappings()`

`{@inheritDoc}`

* **Deprecated**
<BR><BR>

### `@Override public <T extends AbstractCas> T getEmptyCas( final Class<T> var1 )`

`{@inheritDoc}`