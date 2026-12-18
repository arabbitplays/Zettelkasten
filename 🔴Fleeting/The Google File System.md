# The Google File System

## Introduction

- a [[Distributed Systems | distributed]] file system optimized for large files and concurrent appends
	- fault tolerant design
	- optimized for high sustained bandwidth rather than latency
- relatively usual interface but not implemented standard
	- hierarchical directories
	- create, delete, open, close, read, and write
	- snapshot (efficient copy of a file or directory tree)
	- <mark style="background: #FFB86CA6;">record  append</mark> (atomic append)
- can be used as a producer-consumer queue, multiway merge, archive, etc

## Architecture

![[Pasted image 20261210231157.png]]
- a file in split into 64 MP chunks that are stored and replicated separately
	- they are identified by a 64 bit chunk handle
- a single master communicates with multiple chunkservers and clients
	- it keeps the file namespace, access control information, location of chunks, etc
	- namespaces and file-to-chunk mappings are stored persistently as an <mark style="background: #FFB86CA6;">operation log</mark>, locations are queried at startup from the chunkservers 
- data-bearing communication is done directly with the chunkservers
	- they are cached by clients for successive operations
- no caching is done server-side, only the clients cache chunkservers and chunk handles
- the operation log is replicated accross multiple remote machines
	- also the metadata is stored periodically as a checkpoint and a new operation log is started from there
	- on startup, the master loads the last checkpoint and replays the log on that

## Consistency Model

- all file-namespace changes are atomic with a globally defined order
	- everything goes through the master and is ordered by the operation log
- when all writes (also concurrent ones) succeed, the files are consistent
	- all mutations are ordered by a primary replica, that enforces this order for all secondary ones
- when one fails, the region is inconsistent, but record append gurantees, that the data is written atomically at least once
	- the offset is chosen by GFS
- applications can deal with incosistency by making their record identifiable, validateable (checksums) and deduplicating 
	- they need to rely on appending and if order matters, need to write the file in one operation

## System Interactions

- when a chunk needs to be written, the master gives a lease to one of the replicas, making it a <mark style="background: #FFB86CA6;">primary</mark>
	- this also increases the version number of a chunk
	- leases can be extended if needed
	- leases are used to make sure, that no two primaries exist if the network makes the current one unreachable -> he master can just wait the 60 seconds of the lease
- the client recieves the identity of the primary and secondaries and caches them
	- the data is first pushed to all of them into a local buffer
- the primary is responsible the order the concurrent writes (and the ofset to append them) and to share the order to all secondaries
	- once the order is set, it signals the secondaries, that they can append their temporary buffer to the file
- the write is only suceeded, when all replicas report having written the data successfully
	- if not, the client should retry the write
	- and the region is considered inconsistent (some may have written, some not)
![[Pasted image 20261213213304.png|300]]I
- the master orders its own operations by regions of the file namespace 

## Limitations

- the memory of the master limits the number of chunks in the system (since metadata is held in RAM)
- the master is an operations per second bottleneck, since it has to write the new version number to disk, whenever a new primary is picked

---

Origin: http://nil.csail.mit.edu/6.824/2020/papers/gfs.pdf - The Google File System by
Sanjay Ghemawat, Howard Gobioff, and Shun-Tak Leung 
References: 
Tags: #Paper
Created: 10.12.2026

