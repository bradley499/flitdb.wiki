## Technical jargon
FlitDB stores data in a representation similar to rows and columns; this allows you to specify where exactly you wish to: read from, and write to; within the database. In relation to rows and columns, a row in FlitDB is known as a segment, and a column is known as a partition. Each row is a segment; belonging to each partition (column).

## Techniques used
### Value decrements
In order to provide FlitDB with as many partitions and segments as possible (which by default is: 65535 x 65535); the values used to distinguish numeric residences are actually decremented by 1; this allows for storing up to 1 value more than what will fit into the limitations that are present due to the sizing of a standard C `short`.
## FlitDB
### Partitions
A partition is the initial declaration of the grouping of segments. A holds the following data:

#### Skip offset
This states how far away the previous partition of data was.

#### Row count
This states how many rows there are in the partition.

### Segment

A segment is each value block of data which is stored within the database that can be retrieved. A segment holds the following data:

#### Position
This is the position within the partition that the segment is at.

#### Type
This is the data type which is stored in the database. This is stored within just one single byte; and is except from [value decrementing](#Value-decrements). The types are represented with a single numeric character; which are as follows:
|Identifier|Type|
|-|-|
|1|Integer|
|2|Float|
|3|String|
|4|Boolean - `true`|
|5|Boolean - `false`|

#### Length
This is the length of the data that is stored in the database. This is only stored if the [type](#Type) of the data being stored, is of string type (`char *`).

***

All data after each segment is the actual value for that segment. By using the information from the partition and segments, the coordinates of the data itself can be identified and retrieved if required.