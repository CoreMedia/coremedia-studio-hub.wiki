# CoreMedia Studio Hub

## Abstract

The CoreMedia Studio Hub allows to integrate various external
and asset management systems into the Studio library and to preview items of these systems.
It allows you to integrate just about any external system or platform into your CoreMedia system.
The Studio Hub is implemented as a Blueprint extension.


## Terms and Description


| Term | Description |
| ---- | ----------- |
| connector | A specific implementation for this extension, e.g. the YouTube or Dropbox connector. |
| (connector) item | A leaf node of an external system representation inside the of the Studio library tree, implemented trough the interface 'ConnectorItem'. |
| (connector) category | A node, folder or collection of other categories and items inside the Studio library tree, implemented trough the interface 'ConnectorCategory'. |
| (connector) service | The service implementation of the connector that implements the retrieval of categories and items. |


## Features

 * Up- and downloading of items
 * Open items in new browser tabs
 * Open items in the corresponding management system
 * Preview of items (including optional conversions before previewing)
 * Metadata preview of items
 * Creation of CoreMedia content from selected items
 * Bulk content creation of CoreMedia content via drag and drop into the repository
 * Drag'n'drop support to content link-lists
 * Support of content write interceptors (Word to article generation)
 * Automatic invalidation after server side changes
 * Change notifications


## Supported Systems

The given tables shows the list of existing Studio Hub connectors and their feature set.


| Feature | File System | S3 | Dropbox |  RSS | YouTube |
| ------- |:-----------:|:--- |:-----:|:-------:|:------------------:|
| Content Creation | x  | x | x | x | x | x |
| Preview Support | x  | x | x | x | x | x |
| Metadata Extraction | x  | x | x | x | x | x |
| Drag'n'Drop | x  | x | x | x | x | x |
| File Upload | x  | x | x | x | - | - |
| File Download | x | x | x | - | - |
| Invalidation Check | - | - | x | x | - |
| Notifications | - | - | x | x | - |
| Size Column | x | x | x | - | - |

 
## Supported Preview Types

The embedded preview of the Studio Hub comes with some pre-defined preview converters.
These converters are used the generate HTML out of binary files or formats/converts text files.

The following preview conversion are supported:
 * Office documents (Word, Excel, Powerpoint, including other open document standards)
 * Markup files


## Supported File Types

The File System, S3 and Dropbox connector are file based connectors. The list of provided file types can be customized
by adepting the _Connector Item Types_ document. By default, all three connectors share the same settings document for this.

## Search Types

The list of search types, available in the Studio library, depends on the selected connector.
The list of type is defined by the _Connector Item Types_ setting document, so a custom list of types
can be configured for each connector.

For connectors like RSS and YouTube, this settings document is not required since the connector only provides 
one item type. Therefore, the search type combo-box for these connectors only have one entry which is 'All'.

## Aggregated Search

When a connector search is triggered in the Studio library and the current folder selection is a connector, and not 
a connection, search search will be triggered for all connections of the connector. The result will be aggregated 
and shown in the search list. One a concrete connection will be selected, e.g. through the breadcrumb menu, the search is 
limited to the selected connection only.
 
## Metadata Resolvers 

The Studio Hub comes with some pre-defined metadata resolvers that are located in the _connectors-lib_ module.
Metadata resolvers are used to enrich the metadata panel that is shown next to the connector item preview.

For file based connectors, the following metadata resolver are available:
 * _AudioMetaDataResolver_: tries to read the MP3 metadata out of audio files
 * _PdfMetaDataResolver_:  reads the PDF metadata out of a document, like the author's name, page count, etc. 
 * _PictureMetaDataResolver_: read the IPTC metadata out of a picture
 


## Content Creation

This section describes how content is created by the Studio Hub and how to customize it.

### Asynchronous Content Creation

The content that is created for a selection of a connector item depends on the type that is configured
in the _Content Mapping_ document of the corresponding connector type configuration. While the content for an item
is created and opened immediately (if created via dialog), the postprocessing of the content is executed by
the Java backend of the Studio Hub. For the execution time of the postprocessing, the content is locked
by the server. This ensures that the document of the external system can downloaded, converted and put into a content
property without concurrent access of a Studio user. Once the postprocessing is finished, the access to the newly 
created content is released. Note that every content generated from the Studio Hub contains the 'ConnectorId'
to identify the connector and item it has been generated from.

### Bulk Content Creation

The connector framework's Studio part allows to drop a bulk list of items from the list view
into the content repository tree. All dropped items will be converted into CoreMedia content.
Unlike a single content creation via 'QuickCreate' dialog, the newly generated content
of bulk operations won't be opened in a new Studio tab.

### Content Scopes

A duplicate content creation can be avoided by setting the string property 'contentScope' inside a
connection configuration to one of the following values:

| Value | Description |
| ----- | ----------- |
| site | the content for a connector item is only created once per site |
| domain | the content for a connector item is only created once per domain |
| global | the content for a connector item is only created once |
| -EMPTY- | no check is performed and duplicate content creation is allowed |

For bulk content creation, the items for which a content exists will be skipped.
For the content creation dialog, a warning will pop-up, that an existing content already exists.
The user may continue anyway or show the item in the library.

### Content Write Interceptors

The postprocessing of newly created content is implemented using the existing content write interceptor framework.
The Studio Hub searches for all matching write interceptors and executes a _ContentWriteRequest_ for them.
Therefore all existing _ContentWriteInterceptor_ will be applied for these contents too.

The default implementation for filling additional content properties for a connector item 
is implemented in the class _ContentItemWriteInterceptor_. The class used the attributes of a connector item to fill
the corresponding properties of a _CMTeasable_ document.

If additional content should be created out of a connector item, e.g. pictures should be extracted from a RSS feed entry, 
additional write interceptors can be implemented that extract the connector item from the _ContentWriteRequest_ and process
the data individually. A good example for this can be looked up in the class _RssContentItemWriteInterceptor.java_.

### Recursive Content Write Interceptors Calls

If an external system provides complex data structures with additional dependencies to other items, it may be necessary
to create CoreMedia content for these dependencies first.
This can be achieved by injecting the _ConnectorContentCreationService_ to the _ContentWriteInterceptor_ of the
specific connector.

For example, there is an article in an external system we want to create a CoreMedia article from.
If this article references a picture, we want to create a CoreMedia picture first.
So we would first lookup if the picture already exists, then create the _CMPicture_ document otherwise
and finally and link it to the newly created article.

The following code inside the corresponding _ContentWriteInterceptor_ would look like this:

```java
//given: we have generated the connector id of the picture, so we look up existing item and content first
MyConnectorItem externalPictureItem = (MyConnectorItem) myConnectorService.getItem(pictureConnectorId);

Content pictureContent = connectorContentService.findContent(pictureConnectorId, site);
if (pictureContent != null) {
  //yes, the picture exists, so link it to the owner/article
  linkContent(owner, pictureContent);
  return;
}

//we have to create the picture first and put it into the same folder like the article
pictureContent = connectorContentService.createContent(pictureConnectorId, owner.getParent().getPath(), site);

//we have to trigger the post processing to initialize the newly created image
connectorContentService.processContent(pictureContent, externalPictureItem, true);

//finally link the new picuture
linkContent(owner, pictureContent);
```


## Preview Customization

This section describes how to setup the settings document 'Preview Templates', that is linked to connector connections.

### Default Preview Templates

The following XML shows the default "Preview Templates" document that should be located under _/Options/Settings/Options/Connectors_.

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<CMSettings folder="/Settings/Options/Settings/Connectors" name="Preview Templates"
            xmlns:cmexport="http://www.coremedia.com/2012/cmexport">
  <locale></locale>
  <master>
  </master>
  <settings>
    <Struct xmlns="http://www.coremedia.com/2008/struct" xmlns:xlink="http://www.w3.org/1999/xlink">
      <StringProperty Name="audio">&lt;audio controls&gt;&lt;source src=&quot;{0}&quot;&gt;Your browser does not support the audio tag.&lt;/audio&gt;</StringProperty>
      <StringProperty Name="video">&lt;video style="max-width:100%;" src=&quot;{0}&quot; controls&gt;&lt;/video&gt;</StringProperty>
      <StringProperty Name="picture">&lt;img style="max-width:100%;" src=&quot;{0}&quot; /&gt;</StringProperty>
      <StringProperty Name="text">&lt;textarea style=&quot;width:100%;overflow-x: scroll;resize: none;white-space: pre;overflow-wrap: normal;&quot; readonly rows=&quot;16&quot; wrap=&quot;soft&quot;&gt;{0}&lt;/textarea&gt;</StringProperty>
      <StringProperty Name="pdf">&lt;embed style=&quot;width:100%;min-height:300px;&quot; src=&quot;quot;{0}&quot; alt=&quot;quot;pdf&quot;quot; pluginspage=&quot;quot;http://www.adobe.com/products/acrobat/readstep2.html&quot;quot;&gt;</StringProperty>
      <StringProperty Name="youtube">&lt;iframe src=&quot;//www.youtube.com/embed/{0}&quot; class=&quot;cm-video cm-video--youtube&quot; frameborder=&quot;0&quot;
        style=&quot;width:100%;min-height:260px;&quot; webkitAllowFullScreen=&quot;&quot; allowFullScreen=&quot;&quot;&gt;&lt;/iframe&gt;</StringProperty>
    </Struct>
  </settings>
  <identifier></identifier>
</CMSettings>
```

This settings document determines the HTML that is used when the preview for a connector item is shown.
When an item is selected, the type of the icon is determined through it's name (see _Connector Item Types_)
or by the hard coded type value inside the implementation of the corresponding _ConnectorItem_ class.

An item's preview may be converted using a _PreviewConverter_. They can be used to convert binary data
into a human readable format, e.g. converting Word documents to HTML.

Additional metadata that has been extracted during this conversion process can be applied to the _PreviewConversionResult_ too.
If no custom preview is specified, a lookup is made in the template settings and the placeholder will be replaced
with the streaming URL of the item.

### Custom Preview Templates

It's obvious that for some cases the preview configuration with fix template definitions is not sufficient.
E.g. for the RSS connector, the preview can contain several images and additional text.
In that case, the default implementation of the _getPreviewHtml()_ of the _ConnectorItem_ interface
should be overwritten and return custom HTML.

## Studio Customization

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


## Open Issues

 * Delete operation not working for streamable local file system items
 * Proper implementation of search suggestions missing
