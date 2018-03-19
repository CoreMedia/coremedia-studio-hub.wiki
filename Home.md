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


| Feature | File System | S3 | Dropbox |  Watson Content Hub | RSS | YouTube |
| ------- |:-----------:|:--- |:-----:|:-------:|:-------:|:------------------:|
| File Upload | x  | x | x | x | - | - | - |
| File Download | x | x | x | x | - | - |
| Invalidation Check | - | - | x | x | x | - |
| Notifications | - | - | x | x | x | - |
| Status Column | - | - | - | x | - | - |
| Size Column | x | x | x | x | - | - |

 
## Configuration

The configuration of the connector extension consists of different settings documents that can be
put in a global, site-specific or user's home folder.
The CoreMedia Blueprint comes with the following predefined settings documents:


**Connector Types**

The document declares the list of available connector types. It defines the basic configuration that
all instances of these types are initialized with. New types can only be declared in this global settings file,
located in _/Options/Settings/Options/Connector_.
Site specific declarations are currently not supported.
For new connector types, make sure that you configure the type also
in the _ConnectorTypes.properties_ file of the Studio.

The following properties are available for all connector types:

| Property | Mandatory | Description |
| -------- |:---------:| ----------- |
| name | no | The name of the root node shown in the Studio library. If not defined the fallback will be used as described in section 'Studio Customization'. |
| type | yes | The type name of the connector, this will define the type of a connection. |
| itemTypes | no | The _Connector Item Types_ document or empty if each connector item has it's own hard-coded type. |
| previewTemplates | no | The _Preview Templates_ document or empty, when each connector item renders it's own preview HTML. |
| contentMapping | yes | The _Content Mapping_ document for the connector item types. |
| invalidationInterval | no | Interval in seconds used to check if the items of a connector are still up to date. |
| notificationGroups | no | A list of comma separated values identifying the user groups to send notifications too. |
| notificationUsers | no | A list of comma separated values identifying the user names to send notifications too. |

**Connector Item Types**

This document maps file endings or external system item types to a connector item type.
It is linked to the connector type definition inside the _Connector Types_ document.
Connector item types are similar to mime-types and help to determine the type
of preview to show for the current selection and to determine which CoreMedia content to create for it.
Connector item types also support subtypes like _text/html_ or _text/css_.
The extension can use the mediatype and subtype to specify more detailly how the preview
of the item should be generated. By default, implementations of the _ConnectorItem_ interface
will return a value of this configuration. Therefore, an empty 'default' value should always be
provided in this configuration in case a file type has not been mapped yet. Alternatively, a _ConnectorItem_
implementation can return it's own type.

**Content Mapping**

The _Content Mapping_ document maps the defined connector item types to a CoreMedia content type.
It is linked to the connector type definition inside the _Connector Types_ document.

When a content is created out of an connector item, this list is used to determine the type. If the given
connector item type is not found in this list, the _default_ content type will be used.
Note that the item type of a connector must not be necessarily declared in
the _Connector Item Types_ document, but can be returned from the implementation
of the _ConnectorItem_ interface too (see _Connector Item Types_).

**Preview Templates**

The document contains the HTML template that is used to display the preview inside the preview panel.
It is linked to the connector type definition inside the _Connector Types_ document.

**Connections**

The document defines the instances of the connector types.
Each entry contains the actual connection credentials (if required) and
additional configuration attributes.
The _Connections_ content may be declared global in
folder _/Options/Settings/Options/Connector_,
site-specific in folder _Options/Settings/_ or in the users home directory.
This way, it is possible that every user can integrate his or
hers own Dropbox folder/app or S3 bucket.

Every connection can/must configure the following common properties:

| Property  | Mandatory | Description |
| ----------| --------- | ------------- |
| displayName      | false | the name that is used for the connections tree node |
| connectionId   | true | the global unique id of the connection |
| type | true | the type of the connection as defined in _Connector Types_ |
| contentScope | false | the scope to use when duplicate content is checked during content creation |
| previewThresholdMB | false | the max. amount of MB that is allowed to load for rendering it's preview |
| enabled | false | set to false to disable and hide this connection |


The following sections explain the configuration of connections in detail.



### File System Configuration

The file system connector can be used to integrate a system folder that is located on the server side of the studio.
This can be a samba share or any other mounted filesystem. 

#### Sample Connection Struct

```xml
<Struct>
  <StringProperty Name="displayName">My Temp</StringProperty>
  <StringProperty Name="connectionId">tempFolder</StringProperty>
  <StringProperty Name="type">filesystem</StringProperty>
  <StringProperty Name="folder">/tmp</StringProperty>
  <IntProperty Name="previewThresholdMB">10</IntProperty>
  <BooleanProperty Name="enabled">true</BooleanProperty>
</Struct>
```

#### Connection Specific Properties

| Property  | Description |
| ------------- | ------------- |
| folder | the server side folder to embed in the Studio library |



### S3 Configuration

The S3 connector allows to show the content of Amazon S3 buckets in the Studio library.

#### Sample Connection Struct

```xml
<Struct>
  <StringProperty Name="displayName">My S3 Bucket</StringProperty>
  <StringProperty Name="connectionId">myS3Bucket</StringProperty>
  <StringProperty Name="type">s3</StringProperty>
  <StringProperty Name="accessKeyId">enter accessKey here</StringProperty>
  <StringProperty Name="secretAccessKey">enter secretAccessKey here</StringProperty>
  <StringProperty Name="region">eu-central-1</StringProperty>
  <StringProperty Name="bucketName">enter bucket name here</StringProperty>
  <IntProperty Name="previewThresholdMB">40</IntProperty>
</Struct>
```

#### Connection Specific Properties

| Property  | Description |
| ------------- | ------------- |
| accessKeyId | the accessKey value used for authentication |
| secretAccessKey |the secretAccessKey used for authentication |
| region | the region the bucket is located in |
| bucketName | the name of the S3 bucket |



### Dropbox Configuration

The Dropbox connector allows to connect to a Dropbox account with full access or a Dropbox app which access limited
to a specific folder. Visit https://www.dropbox.com/developers for details.
The 'Open In Management System' toolbar action will show the selected item in a new browser tab using
the integrated Dropbox preview.

#### Sample Connection Struct

```xml
<Struct>
  <StringProperty Name="displayName">Dropbox Folder</StringProperty>
  <StringProperty Name="connectionId">dropbox1</StringProperty>
  <StringProperty Name="type">dropbox</StringProperty>
  <StringProperty Name="accessToken">the access token of the app</StringProperty>
  <StringProperty Name="appName">the name of the app configured on dropox.com</StringProperty>
  <IntProperty Name="previewThresholdMB">40</IntProperty>
  <IntProperty Name="invalidationInterval">60</IntProperty>
  <StringProperty Name="notificationGroups">administratoren</StringProperty>
</Struct>
```

#### Connection Specific Properties

| Property  | Description |
| ------------- | ------------- |
| accessToken | the accessToken value used for authentication |
| appName | the (optional) app name if an app is accessed and not the full Dropbox |




### RSS Feed Configuration

The RSS connector can be used to display the feed items of an RSS feed inside the Studio library.
Each feed entry's article can be opened by using the corresponding toolbar button 'Open In Tab'.

#### Sample Connection Struct 

```xml
<Struct>
  <StringProperty Name="displayName">Wired</StringProperty>
  <StringProperty Name="connectionId">wired</StringProperty>
  <StringProperty Name="type">rss</StringProperty>
  <StringProperty Name="url">http://www.wired.co.uk/rss</StringProperty>
  <BooleanProperty Name="enabled">true</BooleanProperty>
  <IntProperty Name="invalidationInterval">60</IntProperty>
  <StringProperty Name="notificationGroups">administratoren</StringProperty>
</Struct>
```

#### Connection Specific Properties

| Property  | Description |
| ------------- | ------------- |
| url | the RSS feed URL |





### YouTube Configuration

Similar to the RSS connector, the YouTube connector shows the list of videos
of a YouTube account, including the defined playlists which are shown as sub-categories of the connector.
The preview integration of the Studio Hub allows to preview the video in the Studio library.
Ensure that http://www.youtube.com is that as valid iframe source in the _application.properties_ for
property _studio.security.csp.frameSrc_.

#### Sample Connection Struct (Channels)

```xml
<Struct>
  <StringProperty Name="displayName">CoreMedia Youtube Channel</StringProperty>
  <StringProperty Name="type">youtube</StringProperty>
  <StringProperty Name="connectionId">youtubeChef</StringProperty>
  <StringProperty Name="credentialsJson">enter JSON here</StringProperty>
  <StringProperty Name="channelId">enter channel id here</StringProperty>
  <BooleanProperty Name="enabled">true</BooleanProperty>
</Struct>
```

The videos to show can also be resolved by using the YouTube username instead of a _channelId_:

#### Sample Connection Struct (Users)
```xml
<Struct>
  <StringProperty Name="displayName">Example.com Youtube Channel</StringProperty>
  <StringProperty Name="type">youtube</StringProperty>
  <StringProperty Name="connectionId">youtubeUserChannel</StringProperty>
  <StringProperty Name="credentialsJson">enter JSON here</StringProperty>
  <StringProperty Name="user">youtube-username</StringProperty>
  <BooleanProperty Name="enabled">true</BooleanProperty>
</Struct>
```

#### Connection Specific Properties

| Property  | Description |
| ------------- | ------------- |
| credentialsJson | the credentials JSON that is used for authentication against youtube |
| channelId | the id of the channel that should be displayed |



### IBM Watson Content Hub

This connector allows you to up- and download assets from the IBM Watson Content Hub and to create CoreMedia
content out of IBM Contents. An introduction to the system is given here:

https://developer.ibm.com/customer-engagement/tutorials/get-hands-on-ibm-watson-content-hub/

To setup the connection, a Bluemix API key is required. The documentation of how this API key can be
retrieved can be read here: https://console.bluemix.net/docs/iam/userid_keys.html#userapikey


#### Sample Connection Struct
```xml
<Struct>
  <StringProperty Name="displayName"></StringProperty>
  <StringProperty Name="connectionId">watson1</StringProperty>
  <StringProperty Name="type">watson</StringProperty>
  <StringProperty Name="managementUrl">https://www.digitalexperience.ibm.com/#/Authoring/Content/All-Content-And-Assets</StringProperty>
  <StringProperty Name="apiKey">enter API key here</StringProperty>
  <StringProperty Name="contentScope">site</StringProperty>
  <IntProperty Name="previewThresholdMB">10</IntProperty>
  <BooleanProperty Name="enabled">true</BooleanProperty>
  <IntProperty Name="invalidationInterval">60</IntProperty>
  <StringProperty Name="notificationGroups">administratoren</StringProperty>
</Struct>
```

#### Connection Specific Properties

| Property  | Description |
| ------------- | ------------- |
| managementUrl | the management URL that is used to open content and assets in the IBM Watson Content Hub user interface |
| apiKey | the BlueID from IBM, used for authentication |

### Content Generation for IBM Watson Content Hub

The content generation out of IBM Watson Content Hub items is more complex than for other connectors.
That's why the connector has it's own _Content Item Types Watson_ configuration which maps not only the
file extensions to item types, but also the names of the IBM content types. Therefore, every IBM content type
should be mapped inside the _Content Item Types Watson_ setting to ensure that the corresponding CoreMedia
content can be generated for it.

The concrete conversion from IBM content to CoreMedia content is implemented in the class _WatsonContentItemWriteInterceptor_.
Since IBM content references other contents that - again - may reference assets, the content creation for an IBM content
object will be executed recursively. This allows to generate a whole page with it's referenced articles and pictures with one click.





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
