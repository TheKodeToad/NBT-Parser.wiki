# Parsing NBT File
This is a simple way of parsing nbt:
```java
File nbtFile = new File("test.nbt");
NBTInputStream nbtInput = new NBTInputStream(new FileInputStream(nbtFile), true);
Tag<?> nbtTag = nbtInput.readTag();
nbtInput.close();
```
This will read `test.nbt` and turn it into a `Tag`.

Most nbt files have a `CompoundTag` at their root. This is how to read a `CompoundTag` and retrieve a string
called "pita_bread":
```java
CompoundMap compoundMap = (CompoundMap) nbtTag.getValue();
String hotdogsValue = (String) compoundMap.get("pita_bread").getValue();
```