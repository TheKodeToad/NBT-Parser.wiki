# Parsing NBT File
This is a simple way of parsing nbt:
```java
File nbtFile = new File("test.nbt");
NBTInputStream nbtInput = new NBTInputStream(new FileInputStream(nbtFile), true);
Tag<?> nbtTag = nbtInput.readTag();
```
This will read `test.nbt` and turn it into a `javaTag`.