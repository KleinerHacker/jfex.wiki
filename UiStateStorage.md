The <code>UiStageStorage</code> is a file based storage to store and reload property values. The storing and loading is triggered automatically if property is registered (reload) or a property value has changed (store). 

Additional you can create own property groups to create a herachical system in storage.

## Usage
The following examples show you the usage of the storage.

### Simple Example
```Java
UiStageStorage.getInstance().getDefaultPropertyGroup().registerProperty("my.key", Integer.class, myIntProperty);
```
In this example a integer property is registered to the default property group. Its value should be stored under the key 'my.key' into the storage file. If the file already contains a value for this property the storage first load the value into the property. If the given property is bound to a UI element, always this element value is changed the storage store the new value into its file.

### Own Group
```Java
UiStageStorage.getInstance().getPropertyGroup("groupName").registerProperty(...);
```
Here the storage creates a new property group, if not exists, and register a new property on it. This creates a custom structure in storage file.

### Register POJO Field
```Java
UiStageStorage.getInstance().getDefaultPropertyGroup().registerProperty("my.key", Integer.class, () -> getValue(), v -> setValue(v), valueObserver);
```
In this example the registered property is a POJO with an observable value that controls the POJO instance itself. So you see you don't need a property to use the storage.

### Correcting Invalid Values
```Java
UiStageStorage.getInstance().getDefaultPropertyGroup().registerProperty("my.key", Integer.class, myIntProperty, v -> Math.max(0, Math.min(100, v));
```
Here you see thge usage of a value corrector function. So you can check and manipulate the value before it is stored into the property or in the storage file.

### Change Filename
```Java
UiStageStorage.getInstance().setFilename(".ui-config");
```
So you can change the filename. Default is '.ui'.

## Supported Types
Not all types are supported for the storage system; here is a list with all supported types:
* Byte, Short, Integer, Long
* Float, Double
* BigInteger, BigDecimal, Number
* String, Character
* Boolean
* Enumerations