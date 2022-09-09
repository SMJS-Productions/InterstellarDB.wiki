InterstellarDB comes with a pre-defined binary structure which saves the structures and entries in a system similar to UNIX INodes.

## Data Types

All binary data blocks are annotated by 2 bytes that represents the type of data, these bytes are handled as binary flags and can be merged together in specific situations to annotate differing types. All numeric types use the big endian format.

| Type                    | Byte     | Length  |
|-------------------------|----------|---------|
| [INode](#inode)         | `0x0000` | N.A.    |
| NULL                    | `0x0001` | N.A.    |
| [Structure](#structure) | `0x0002` | N.A.    |
| [Array](#array)         | `0x0004` | N.A.    |
| [String](#string)       | `0x0008` | N.A.    |
| [WString](#string)      | `0x0010` | N.A.    |
| Bool                    | `0x0020` | 1 Byte  |
| Char                    | `0x0040` | 1 Byte  |
| WChar                   | `0x0080` | 2 Bytes |
| Short                   | `0x0100` | 2 Bytes |
| Integer                 | `0x0200` | 4 Bytes |
| Float                   | `0x0400` | 4 Bytes |
| Long                    | `0x0800` | 8 Bytes |
| Double                  | `0x1000` | 8 Bytes |

## INode

All structures are defined with INodes to allow the implementation to parse the requested data blocks without having to read the entire binary file.

| Field        | Type                                                                       | Description                                                          |
|--------------|----------------------------------------------------------------------------|----------------------------------------------------------------------|
| Annotation   | `0x0000`                                                                   | The annotation to tell the implementation that it's reading an INode |
| Structure    | [Structure](#structure) (optional)                                         | A structure definition for the provided entries, if it's left empty it's referring to other INodes         |
| Length       | [Integer](#data-types)                                                     | The amount of entries in the INode                                   |
| Entry Name   | [String](#string) or [WString](#string) or [Integer](#data-types)          | The name or index representing the entry. If the structure is an INode the entry name has to be a string |
| Entry Offset | [Integer](#data-types) or [Long](#data-types) (based on the 64-bit option) | The offset of the entry relative to the end of this field            |
| etc...       | N.A.                                                                       | A repeat of the previous 2 fields                                    |

## Structure

Every INode can have a structure definition which specifies the structure of the entries it will reference. These entries will be a tuple of values representing this structure. This does mean that the order of the specified entries has to match the order of the data blocks implementing this structure.

| Field      | Type                                                              | Description                                                             |
|------------|-------------------------------------------------------------------|-------------------------------------------------------------------------|
| Annotation | `0x0002`                                                          | The annotation to tell the implementation that it's reading a structure |
| Length     | [Integer](#data-types)                                            | The amount of entries in the structure                                  |
| Field name | [String](#string) or [WString](#string)                           | The name of the object field                                            |
| Field Type | [Any annotation](#data-types) as flags or [Structure](#structure) | The type flags of the field with a full structure definition if needed. Structures and arrays have to be annotated on a separate set of bytes. If it's an overloaded structure, simply follow up the structure definition with another structure annotation and definition. If the type contains an array, then the array annotation has to be followed up with a dedicated field type |
| etc...     | N.A.                                                               | A repeat of the previous 2 fields                                      |

## Array

Arrays are used as tuples by every data block to save the data in a more efficient way. However, a data block can contain multiple arrays. An INode can also have an array as structure definition.

| Field      | Type                   | Description                                                                         |
|------------|------------------------|-------------------------------------------------------------------------------------|
| Annotation | `0x0004`               | The annotation to tell the implementation that it's reading an array                |
| Length     | [Integer](#data-types) | The amount of entries in the array                                                  |
| Entries... | N.A.                   | The annotated entries. If the contents is an object, it should be stored as a tuple |

## String

Strings are used to save a list of chars in the database. This can either be a WString (Wide String which supports 16 bit chars) or a normal string.

| Field      | Type                                                    | Description                                                          |
|------------|---------------------------------------------------------|----------------------------------------------------------------------|
| Annotation | `0x0008` or `0x0010`                                    | The annotation to tell the implementation that it's reading a string |
| Length     | [Integer](#data-types)                                  | The amount of chars in the string                                    |
| Chars...   | [Char](#data-types) or [WChar](#data-types) unannotated | The chars in the string                                              |

## DB Info

The binary file starts with a data block containing information about the database. This data block is always the first block in the file.

| Field              | Type                               | Description                                                                  |
|--------------------|------------------------------------|------------------------------------------------------------------------------|
| Annotation         | `0x11DE784A`                       | The magic number (possibly?) telling the implementation that it's a database |
| Version            | [Integer](#data-types) unannotated | The version of the database                                                  |
| 64-Bit             | [Bool](#data-types) unannotated    | Whether the pointers in the database are 64-bit or not                       |
| Creation timestamp | [Long](#data-types) unannotated    | The UNIX timestamp representing the creation date                            |
| Edit timestamp     | [Long](#data-types) unannotated    | The UNIX timestamp representing the last edit date                           |

## Data Tuple

Just like an [array](#array) this data block consists of an array annotation, annotated length integer and annotated entries. These blocks are interpreted to follow the order of the [structure](#structure) fields. If the structure has nested structures or arrays, simply annotate them accordingly with a length field, however, populate them as a tuple without specifying field names.

## Base File

The binary file is expected to have a specific base structure so that the implementation can properly read the file.

| Field      | Type                              | Description                                                                |
|------------|-----------------------------------|----------------------------------------------------------------------------|
| DB Info    | [DB Info](#db-info)               | The first block in the file containing some essential database info        |
| Base INode | [INode](#inode) with no structure | The INode that points to INodes containing info about the saved structures |
