In this tutorial, we will implement a connector for the Studio Hub.
The example connector will be implemented as a separate extension.

## Prerequisites

- make sure you have the latest CoreMedia Blueprint
- make sure that you have the Studio Hub extension installed: in binary or source format (//TODO add link)


# Step 1 - Extension Setup

First of all we have to create a new extension with a _studio_ and _studio_ lib module.
The extension created in this tutorial is called _studio-hub-example_ and can
be downloaded [[downloads/studio-hub-example-step-1.zip|here]].

 * Download the empty example modules and put it into the _extensions_ folder of your CoreMedia Blueprint.
 * Unpack the zip archive.
 * Link the new extension as _module_ into the parent _pom.xml_.
 * Make sure that the example extension has the correct group _groupId_ and _version_ in both _pom.xml_ files.
 * Add the example extension to your _workspace-configuration/managed-extensions.txt_ file.
 * Execute the extension tool to update your configuration poms for the Studio client and server libraries.

### Checkpoint

 * The file _modules/extension-config/studio-extension-dependencies/pom.xml_ file contains the artifact _studio-hub-example_.
 * The file _modules/extension-config/studio-lib-extension-dependencies/pom.xml_ file contains the artifact _studio-hub-example_.
 * The rebuild Studio webapp is started with the additional plugin _Studio Hub Example_ (there won't be anything to see in the Studio library yet!).
 * IDEA has the modules detected properly and you see the following structure:

 [[images/maven-modules.png|Studio Hub Example in IDEA]]

# Step 2 - Implementing the Studio Module (Backend)

The empty example module already contains the classes that are required when implementing a new connector.
In this step, we ill implement the minimal set of methods so that we get a visual feedback of the connector in the Studio.
This section shows you how to implement the Studio Hub classes to integrate you own external system.

### ConnectorService Implementation

The _ConnectorService_ implementations provides all functionality of the connector, starting from
providing the categories and items to up- and downloading of assets.

#### Init and Shutdown

The _init_ method is invoked when a new connection is created. It is usually used
to use the given context to create a connection to an external system.
If the method returns _false_ or throws an exception, the connection is not active
and won't be shown in the Studio library tree.
The _ConnectorContext_ object that is passed here must be stored as object variable to the service.


```java
@Override
public boolean init(@Nonnull ConnectorContext context) throws ConnectorException {
    this.context = context;
    LOG.info("Studio Hub example initialized.");
    return true;
}
```

The _shutdown_ method is invoked when a connection is invalided. This occurs
when the settings of a connection are changed. In that case the shutdown method
may be implemented to ensure a clean shutdown of existing connections.
Since we have no connection, we can also remove the method from the class
since an empty default implementation already exist in the interface.

#### Creating the Root Category

Categories are provided by implementing the method _getRootCategory_ and _getCategory_.
As a general rule every model that is created here should be provided with the immediate parent
and child objects. So a category should always know it's parent, child categories and items.

So let's start implementing the _getRootCategory_ method:

```java
@Nonnull
@Override
public ConnectorCategory getRootCategory() throws ConnectorException {
    if(rootCategory == null) {
      String name = this.context.getProperty("diplayName");
      List<ConnectorCategory> childCategories = Collections.emptyList();
      List<ConnectorItem> childItems = Collections.emptyList();
      ConnectorId id = ConnectorId.createRootId(context.getConnectionId());
      rootCategory = new ExampleConnectorCategory(id, context, name, null, childCategories, childItems);
    }
    return rootCategory;
}
```

Since the root category is called from several other methods, we cache it as object variable.
Also, we assume that the _StringProperty_ _displayName_ was configured in the connection settings for the connector.
All required parameters for a category are passed as constructor parameters, therefore we have
to adept the _ExampleConnectorCategory_ to return the given values:

```java
public class ExampleConnectorCategory implements ConnectorCategory {
  private ConnectorId id;
  private ConnectorContext context;
  private String name;
  private ExampleConnectorCategory parent;
  private List<ConnectorCategory> childCategories;
  private List<ConnectorItem> childItems;

  public ExampleConnectorCategory(ConnectorId id,
                                  ConnectorContext context,
                                  String name,
                                  ExampleConnectorCategory parent,
                                  List<ConnectorCategory> childCategories,
                                  List<ConnectorItem> childItems) {
    this.id = id;
    this.context = context;
    this.name = name;
    this.parent = parent;
    this.childCategories = childCategories;
    this.childItems = childItems;
  }

  @Nonnull
  @Override
  public List<ConnectorCategory> getSubCategories() {
    return childCategories;
  }

  @Nonnull
  @Override
  public List<ConnectorItem> getItems() {
    return childItems;
  }

  @Override
  public boolean isWriteable() {
    return false;
  }

  @Override
  public ConnectorId getConnectorId() {
    return id;
  }

  @Nonnull
  @Override
  public String getName() {
    return name;
  }

  @Nonnull
  @Override
  public ConnectorContext getContext() {
    return context;
  }

  @Nullable
  @Override
  public ConnectorCategory getParent() {
    return parent;
  }

  @Nonnull
  @Override
  public String getDisplayName() {
    return getName();
  }

  @Nullable
  @Override
  public Date getLastModified() {
    return null;
  }

  @Nullable
  @Override
  public String getManagementUrl() {
    return null;
  }

  @Override
  public Boolean isDeleteable() {
    return false;
  }

  @Override
  public Boolean delete() {
    return false;
  }
}
```

#### Creating the Child Categories

We now have a valid root category, but without any items or sub-categories.
The initial example shown above only returns an empty list for child categories.
For a concrete service implementation, we would have some kind of client API here
that would give us the child categories of the root category. In our example however,
we simple create two subcategories for the root category manually and store them as object variables:

```
@Nonnull
@Override
public ConnectorCategory getRootCategory() throws ConnectorException {
    if(rootCategory == null) {
      String name = this.context.getProperty("diplayName");
      List<ConnectorCategory> childCategories = new ArrayList<>();
      List<ConnectorItem> childItems = Collections.emptyList();
      ConnectorId id = ConnectorId.createRootId(context.getConnectionId());
      rootCategory = new ExampleConnectorCategory(id, context, name, null, childCategories, childItems);

      //create fix child categories
      ConnectorId category1Id = ConnectorId.createCategoryId(context.getConnectionId(), "A");
      subCategory1 = new ExampleConnectorCategory(category1Id, context, "Sub A", rootCategory, Collections.emptyList(), Collections.emptyList());
      childCategories.add(subCategory1);

      ConnectorId category2Id = ConnectorId.createCategoryId(context.getConnectionId(), "B");
      subCategory2 = new ExampleConnectorCategory(category2Id, context, "Sub B", rootCategory, Collections.emptyList(), Collections.emptyList());
      childCategories.add(subCategory2);
    }
return rootCategory;
}
```

The implementation of the _getCategory_ method is simple now, since we already know all existing categories.
Once again: for a concrete service implementation we would use a client API here.

```java
@Nullable
@Override
public ConnectorCategory getCategory(@Nonnull ConnectorId id) throws ConnectorException {
    if(id.isRootId()) {
      return rootCategory;
    }

    if(id.equals(subCategory1.getConnectorId())) {
      return subCategory1;
    }

    if(id.equals(subCategory2.getConnectorId())) {
      return subCategory2;
    }
    return null;
}
```