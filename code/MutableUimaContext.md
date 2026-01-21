## `final public class MutableUimaContext implements UimaContext`

While unconventional, it is occasionally useful to easily add or change configuration parameters in a uima context.

* **Author:** SPF , chip-nlp
* **Version:** %I%
* **Since:** 10/5/2018

### `public MutableUimaContext( final UimaContext uimaContext )`

* **Parameters:**
    * `uimaContext` — a uimacontext upon which to build.

### `public void setConfigParameter( final String name, final Object value )`

Add a configuration parameter to the default parameter group.

* **Parameters:**
    * `name` — name of parameter
    * `value` — value of parameter

### `public void setConfigParameter( final String groupName, final String name, final Object value )`

Add a configuration parameter to the given parameter group.

* **Parameters:**
    * `groupName` — name of the parameter group
    * `name` — name of parameter
    * `value` — value of parameter

### `@Override public Object getConfigParameterValue( final String name )`

{@inheritDoc}

### `@Override public Object getConfigParameterValue( final String groupName, final String name )`

{@inheritDoc}

### `@Override public String[] getConfigurationGroupNames()`

{@inheritDoc}

### `@Override public String[] getConfigParameterNames( final String groupName )`

{@inheritDoc}

### `@Override public String[] getConfigParameterNames()`

{@inheritDoc}

### `@Override public String getSharedSettingValue( final String name ) throws ResourceConfigurationException`

{@inheritDoc}

### `@Override public String[] getSharedSettingArray( final String name ) throws ResourceConfigurationException`

{@inheritDoc}

### `@Override public String[] getSharedSettingNames()`

{@inheritDoc}

### `@Override public Settings getExternalOverrides()`

{@inheritDoc}

### `@Override public org.apache.uima.util.Logger getLogger()`

{@inheritDoc}

### `@Override public InstrumentationFacility getInstrumentationFacility()`

{@inheritDoc}

### `@Override public URL getResourceURL( final String name ) throws ResourceAccessException`

{@inheritDoc}

### `@Override public URI getResourceURI( final String name ) throws ResourceAccessException`

{@inheritDoc}

### `@Override public String getResourceFilePath( final String name ) throws ResourceAccessException`

{@inheritDoc}

### `@Override public InputStream getResourceAsStream( final String name ) throws ResourceAccessException`

{@inheritDoc}

### `@Override public Object getResourceObject( final String name ) throws ResourceAccessException`

{@inheritDoc}

### `@Override public URL getResourceURL( final String name, String[] params ) throws ResourceAccessException`

{@inheritDoc}

### `@Override public URI getResourceURI( final String name, String[] params ) throws ResourceAccessException`

{@inheritDoc}

### `@Override public String getResourceFilePath( final String name, String[] params ) throws ResourceAccessException`

{@inheritDoc}

### `@Override public InputStream getResourceAsStream( final String name, String[] params ) throws ResourceAccessException`

{@inheritDoc}

### `@Override public Object getResourceObject( final String name, String[] params ) throws ResourceAccessException`

{@inheritDoc}

### `@Override public String getDataPath()`

{@inheritDoc}

### `@Override public Session getSession()`

{@inheritDoc}

### `@Override @Deprecated public SofaID mapToSofaID( final String var1 )`

{@inheritDoc}

* **Deprecated**

### `@Override public String mapSofaIDToComponentSofaName( final String var1 )`

{@inheritDoc}

### `@Override @Deprecated public SofaID[] getSofaMappings()`

{@inheritDoc}

* **Deprecated**

### `@Override public <T extends AbstractCas> T getEmptyCas( final Class<T> var1 )`

{@inheritDoc}