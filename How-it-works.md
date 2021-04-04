## Technical jargon
FlitDB stores data in a representation similar to rows and columns; this allows you to specify where exactly you wish to: read from, and write to; within the database. In relation to rows and columns, a row in FlitDB is known as a segment, and a column is known as a partition. Each row is a segment; belonging to each partition (column).

## Techniques used
### Value decrements
In order to provide FlitDB with as many partitions and segments as possible (which by default is: 10000 x 1000); the values used to distinguish numeric residences are actually decremented by 1; this allows for storing up to 1 value more than what will fit into the limitations put in place to allow for each part of partition and segment values. For example if you wish to write data into partition `10000`, the size of the partition [skip offset](#Skip-offset) is only 4 bytes; and `10000` is 5 bytes; so it is decremented by 1, to make it `9999`; this still is equal to `10000` in FlitDB's eyes, as it will automatically account for that when reading and writing data.

## FlitDB
### Partitions
A partition is the initial declaration of the grouping of segments. A partition is 7 bytes long; it holds the following data:

#### Skip offset
This states how far away the previous partition of data was. This is stored within 4 bytes.

#### Row count
This states how many rows there are in the partition. This is stored within 3 bytes.

### Segment

A segment is each value block of data which is stored within the database that can be retrieved. A segment is 8 bytes long; and it holds the following data:

#### Position
This is the position within the partition that the segment is at. This is stored within 3 bytes.

#### Length
This is the length of the data that is stored in the database. This is stored within 4 bytes.

#### Type
This is the data type which is stored in the database. This is stored within just one single byte; and is except from [value decrementing](#Value-decrements). The types are represented with a single numeric character; which are as follows:
|Identifier|Type|
|-|-|
|1|Integer|
|2|Double|
|3|Float|
|4|String|
|5|Boolean|

***

All data after each segment is the actual value for that segment. By using the information from the partition and segments, the coordinates of the data itself can be identified and retrieved if required.