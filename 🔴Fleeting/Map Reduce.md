# Map Reduce

## Introduction

- framework for writing algorithms for [[Distributed Systems]]
	- can also be used to quantify parallel algorithm runtime, see [[Parallel Machinemodels]]
- initially developed by google to reduce engineering overhead for their different algorithms 
- users only define a map and a reduce function, which are applied in a distributed way to some data
	- classic example: work counting
		- map: split the document into words, for each word, emit (word, 1)
		- reduce: sum up the whole value array
![[Pasted image 20241029092252.png |400]]

- requires a lot of network communication for the shuffle step
- many real world applications chain MapReduce operations, so distributing the output may need even more network communication

## Implementation

1. The user program froks into a master, some number of map workers and some number of reduce workers
2. The input is split into $M$ regions, that are distributed to some the map workers
	- they produce the intermediate key-value pairs on their disk
	- the position and size of these results is sent to the master
3. The intermediate space is split into $R$ regions and assigned to the reduce workers
	- this is done with $hash(key)\ mod\ R$ 
	- they get their data through a remote get
	- they sort the data and apply the reduce function

- fault tolerance is built in
	- the master pings the workers, and if one does not respond, its task is set to idle again and is addigned to another worker for completion
	- master failure is unlikely, but it can also write checkpoints of its data structures
	- output files must be writte atomically 
		- a map worker produces $R$ files, which names are sent to the master which records them
		- a reduce worker produces only one file 

## Refinements

- different split functions can be used, to achieve that the outputs of a group of keys land on one machine
	- e.g. $hash(host(urlKey))\ mod\ R$ lets all urls of a given host land in the same output file
- combiner functions can be added when reduce is cummulative and associative
	- is often the same a the reduce, but is applied by the map worker on their partial results before writing to intermediate space
---

Origin: http://nil.csail.mit.edu/6.824/2020/papers/mapreduce.pdf - MapReduce: Simplified Data Processing on Large Clusters by Jeffrey Dean and Sanjay Ghemawa
References: 
Tags: #Paper
Created: 08.12.2026

