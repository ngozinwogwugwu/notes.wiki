# Storage & Retrieval
A database has two jobs:
1. store data
2. retrieve data
it's important to pick the most appropriate storage engine for your application. Main types optimize for one of two things:
- transactional workloads
- analytics

## Table of Contents
- [Database Data Structures](#database-data-structures)
  - [Hash Indexes](#hash-indexes)
  - [SSTables & LSM-Trees](#sstables-and-lsm-trees)
  - [B-Trees](#b-trees)
  - [Other Indexing Structures](#other-indexing-structures)
- [Data Warehousing](#data-warehousing)
- [Column Oriented Storage](#column-oriented-storage)
  - [Column Compression](#column-compression)
  - [Sorting Columns](#sorting-columns)
  - [Views and Cubes](#views-and-cubes)

## Database Data Structures
**Log File:** *an append only sequence of records*. This is the simplest form of a database. Appending takes O(1), but reading takes O(n), so let's not.

Solution? The **index**, *a data structure to help you find a key in a database*. This structure is *derived* from primary data. It makes it so that writing takes a little longer, but it's almost always worth it.

### Hash Indexes
*A **hash index** is an in-memory hash map of **keys** and **byte offsets***. The database uses the hash index to read values from disk.
- **Segment Files**: What you get when you separate out your database into a set of files. Because segment files are separated out and can exist without getting read, we can *merge* and *compact* them in the background
- **Compaction**: getting rid of duplicates in a log file. You do this to decrease the amount of space your database takes up
- **tombstones**: a deletion record for an append-only log file

There are a few ways we can make log files more resilient and efficient:
- it saves space to safe log files in binary format
- if you store a hash map for each segment on disk, you can recover after a crash more quickly
- Use checksums to prevent corrupted data

Append only design is nice because it's so simple. This means that you can write quickly, and crash recovery is straightforward. Also, you can merge segments quickly because you don't have to worry about them being updated while you're merging them.

On the other hand, append-only design has some limitations. The hash table must fit in memory for this to work, so append only design is better for situations where you have lots of writes to a view keys. Also, range queries are pretty inefficient

### SSTables & LSM-Trees
**Sorted String Table** (SSTable), **Log-Structured Merge-Tree** (LSM-Tree): What we get when we sort a segment file by key. In order to make sure the LSM-Tree is sorted, you need the following:
1. An in-memory memtable
    - The memtable represents a tree structure, so you insert key/value pairs in order
    - When the memtable gets too big, you save it to disk as a segment file
2. On-disk Segment files
    - You merge and compact these segment files from time to time
    - in the event of a tie on merge, the most recent key/value pair is what you pay attention to
3. An on-disk log file
    - write to this log file every time you insert a value into the memtable
    - this protects agains crashes
If you want to read from this type of database structure, you conduct a search starting with the most recent thing. This means that you start with the memtable, then move on to the on-disk segments.

There are a few ways to optimize LSM-Trees:
- **Bloom filters**: memory efficient data structures. Use these to approximate the contents of a data set
- **Size-tiered compaction**: Newer SSTables are smaller, and they get bigger as they get older. These older SSTables get accessed less often, so merging is less disruptive
- You can also infer the location of a key's byte offset based on the location ok keys around it, so you don't need to keep all of the keys in memory

LSM Trees have faster writes and better compression than B-Trees.
- BUT if you end up compressing data, and the process coincides with that data being queried, it will cause a bottleneck
- compressing data takes longer for big databases, so LSM trees don't really scale

### B-Trees
The standard implementation for almost all relational databases (and many non-relational databases)
  - information is stored in key/value pairs. These key/value pairs are stored in pages
  - to find the value of a key, you traverse the tree
  - to add a key, you find a page whose range the key is in. If it fits, great. Add it to the page. Otherwise, you'll need to split the page into two half pages, add the new value, and update the parent of the original page to point to the new pages

Important things to know about B-Trees:
  - **pages** (blocks): chunks of data (usually 4kb chunks). These act as nodes for the tree
  - **the root**: entry point for tree traversal. Contains references to other pages in the tree
  - **leaf pages**: endpoint of a tree traversal. Contains values (or at least pointers to values)
  - **branching factor**: number of references per page. This usually determines the key depth. *A B-tree with n keys has a depth of O(log(n))*
  - B-Trees have faster reads than LSM Trees, but slower writes. This is because of **write amplification**, the fact that you often have to make several writes to several locations for each update because of the structure of B-Trees.

#### Making B-Trees Reliable, Optimized
A **Write-Ahead Log** (WAL, redo log): is an additional append-only file on disk
  - every time you update a B-Tree, you also update this WAL
  - protects against crashes. You can use the WAL to reconstruct updates 

You can use a **Copy-on-write Scheme** as an alternative to a WAL
  - Instead of inserting to a page, just make a new page with all of the original data, plus the key/value pair you want to insert
  - When you're done with that, update the references of the parent page

You can also abbreviate keys to increase the branching factor.

It's also good to keep pages close to each other. This decreases the overhead required to jump from one page to another when you're traversing the tree

### Other Indexing Structures
Secondary indexes (as opposed to primary keys) are usually used to perform *efficient joins*
- you have to get around the fact that these second indexes are not unique. You do this by including a row identifier
- you can represent secondary indexes using B-Trees or LSM trees

#### Storing values in the index
- **Clustered Index**: an index that stores an entire row. These make for faster reads, but require more storage and write overhead
- **Nonclustered Index**: an index that stores references to rows. These require less storage and are faster to write to, but a query has to jump to the *heap file*, which takes more time
- **Heap File**: Place where the rows are stored. Often unordered. References in a nonclustered index point to the heap
- **Covering Index**: (AKA **Index with included columns**) a compromise between a clustered and nonclustered index. It stores *some* of the columns in a row, but not all

#### Multi Column Indexes
- **Concatenated Index**: most common multi-column index, and it just combines columns in a specific order
- **R-Trees**: specialized spacial indexes. One alternative to R-Trees is to transalte 2-D spacial indexes into a single number

#### Fuzzy Indexes
These allow for mispelling and assume you don't have the exact key. One way to do this is to use an in-memory SSTable to determine the offset (or how bad your mispelling can be)
- Full-text search engines (like lucene) do this

#### In-memory Databases

## Data Warehousing

