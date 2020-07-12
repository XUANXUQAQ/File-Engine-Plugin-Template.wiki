# File-Engine uses jna to load native library.
**[Java-Native-Access](https://github.com/java-native-access/jna).**

## The following are the libraries owned by File-Engine:
1. getAscII.dll

   Returns the ascii sum of the string.
```java
   int getAscII(String str);
```

2. isLocalDisk.dll

   Check if the disk is a local disk or removable disk.
```java
   boolean isLocalDisk(String path);
```


3. isNTFS.dll

   Check if the disk is formatted as NTFS.
```java
   boolean isDiskNTFS(String disk);
```

**You can also make your own library, and use them in the plugin.**