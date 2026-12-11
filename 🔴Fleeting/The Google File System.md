# The Google File System

## Introduction

- a [[Distributed Systems | distributed]] file system optimized for large files and concurrent appends
	- fault tolerant design
	- optimized for high sustained bandwidth rather than latency
- relatively usual interface but not implemented standard
	- hierarchical directories
	- create, delete, open, close, read, and write
	- snapshot (efficient copy of a file or directory tree)
	- record  append (atomic append)
- can be used as a producer-consumer queue, multiway merge, archive, etc

## Architecture

![[Pasted image 20261210231157.png]]
- a file in split into 64 MP chunks that are stored and replicated separately
	- they are identified by a 64 bit chunk handle
- a single master communicates with multiple chunkservers and clients
	- it keeps the file namespace, access control information, location of chunks, etc
	- namespaces and file-to-chunk mappings are stored persistently as an operation log, locations are queried at startup from the chunkservers 
- data-bearing communication is done directly with the chunkservers
	- they are cached by clients for successive operations
- no caching is done server-side, only the clients cache chunkservers and chunk handles
- the operation log is replicated accross multiple remote machines
	- also the metadata is stored periodically as a checkpoint and a new operation log is started from there
	- on startup, the master loads the last checkpoint and replays the log on that
	- 


---

Origin: http://nil.csail.mit.edu/6.824/2020/papers/gfs.pdf - The Google File System by
Sanjay Ghemawat, Howard Gobioff, and Shun-Tak Leung 
References: 
Tags: #Paper
Created: 10.12.2026

