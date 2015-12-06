# Virtual File System
## Virtual File System Core
### 1. Representation
#### 1.1. General
The virtual file system is a virtual disk where a tree structure of files and directories is stored. A node of the virtual file system is called VNode and it can be a file or a directory. Each virtual file system has a root directory which is the root of its tree structure. A VNode is an object containing useful data of an element of the virtual file system (name, size, etc). This VNode tree structure is loaded on the memory when a virtual file system is loaded by a thread. We call "virtual disk file" the file on the host file system where a virtual file system stores its tree structure as well as its files' contents. To prevent memory saturation, a VNode does not contain the binary data content of the files. However, a VNode representing a file contains a "link" to where its content is stored in the virtual disk file. This aspect will be presented in details in the next section. 

Path names on a virtual file system are formatted in the following way: `/directory1/directory2/file.ex`. All absolute path names begin with `/` which refers to the root directory. The virtual file system can handle both absolute and relative paths. We call "path name" the path + name of a VNode, and "path" the path to the VNode without including its name at the end.

#### 1.2. Data storage
The virtual disk file is stored on the host file system and it is formatted in the following way:
- A header of 12 bytes (integer of 4 bytes + long of 8 bytes) where we store the length of the serialized VirtualFileSystem object data, and the position from where it starts.
- a space divided into blocks of 1 KB each where files contents will be stored. These blocks are also divided into two parts:
  - 1016 bytes of content data.
  -  8 bytes of a long value containing the position (in the virtual disk file) to the next block that contains the next part of data that composes a file (-1 if it doesn't exist).

A file data content is thus stored in a linked list of blocks. The `File` class contains the position of the first block of data from where this linked list start. The number of blocks in a virtual disk is set when calling its constructor. It depends on the dimension of this virtual disk which is given by the user.
- the rest of the file contains the serialized `VirtualFileSystem` object. The position from where it starts as well as its length are stored in the 12 bytes header. 

For read/write bytes operations we used `java.io.RandomAccessFile` to access the virtual disk file. It allows a flexible access of the file so that we can modify bytes in a certain position. The content of a file in the virtual file system can be read in the following way : loading the serialized `VirtualFileSystem` object from the virtual disk file on the host file system. Getting the position of the first data block from where the file's content starts, it is stored in an attribute of the `File` object. Then, reading the data blocks one by one until reaching the end of the file's content.
![fig](http://challengehack.com/~ayoub/fig1.png)
This file structure is inspired from the Unix file system. It stores data on blocks on the hard drive and keeps track of their positions. They are not necessarly successive blocks. A node of these kind of file systems is called _inode_ (a complex version of our representation: `VNode`) and it contains only the metadata of the file (owner, size, date of creation, absolute path, etc) and the position of the first block which contains the content data. if a single block is not enough to store the entire content of the file, another one is created _inderect block_ and so on until the hole content is stored. At the end of storage operation, a linked list is created on the hard drive. This allows a dynamic storage so that if we want to modify the file content later, the other files contents will not be modified or moved as it can happen if the system used a sequential storage method.

### 2. UML class diagram
![fig](http://challengehack.com/~ayoub/uml.png)