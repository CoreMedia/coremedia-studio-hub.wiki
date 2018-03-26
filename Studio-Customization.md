Developing new connectors requires client-side Studio customization too. These customization are easily done by overriding
the connector property files of the Connector Studio plugin. Examples for overriding property files
can be found in documentation or the file 'BlueprintFormsStudioPlugin.mxml' inside the CoreMedia Blueprint.

### Adding New Connector Types

For technical reasons, the list of available connectors can not be resolved through a REST call, but
must be configured inside a Studio properties files. The list of available connectors is located
inside the _ConnectorTypes.properties_ file which contains:

```
connector_types = filesystem,s3,youtube,rss,dropbox,watson
```

The entry can be overwritten with additional connector types in a CSV format.


### Customizing Labels and Icons

The property file _ConnectorsStudioPlugin.properties_ contains the label and icon values
for connector categories and items. New entries can simply be added by overriding this file.
If a connector item type has a subtype, e.g. _text/html_, only the last segment is used
to determine the label or icon.

The file expects entries in the following format:

#### Connectors
```
connector_type_<CONNECTOR_TYPE>_name = <TYPE_LABEL>
connector_type_<CONNECTOR_TYPE>_icon = Resource(key='<KEY_FOR_ICON>', bundle='com.coremedia.icons.CoreIcons')
```
For icon values, we recommend to use the existing _CoreIcons_ resource.
If a _name_ property is set for the connector type inside the _Connector Types_ document, this _name_ property will be ignored.


#### Categories
```
category_type_<CONNECTOR_CATEGORY_TYPE>_name = <TYPE_LABEL>
category_type_<CONNECTOR_CATEGORY_TYPE>_icon = Resource(key='l<KEY_FOR_ICON>', bundle='com.coremedia.icons.CoreIcons')
```
For icon values, we recommend to use the existing _CoreIcons_ resource.

#### Items
```
item_type_<CONNECTOR_ITEM_TYPE>_name = <TYPE_LABEL>
item_type_<CONNECTOR_ITEM_TYPE>_icon = Resource(key='<KEY_FOR_ICON>', bundle='com.coremedia.icons.CoreIcons')
```
For icon values, we recommend to use the existing _CoreIcons_ resource.

#### Item Status
If a _ConnectionItem_ implementation returns a non-null value for the _status_ field, the optional status column
can be used to visualize the status with an icon. The status column is only visible
when the field is set for all connector items. The status string will be replaced with an icon using the following pattern:
```
item_status_<ITEM_STATUS>_icon = Resource(key='<KEY_FOR_ICON>', bundle='com.coremedia.icons.CoreIcons')
```

#### Meta Data Labels
The keys of metadata are automatically formatted as camel-case with separated white spaces.
If a custom label should be applied for a metadata key, a value can be configured with the following format:
```
metadata_<KEY> = <VALUE>
```

