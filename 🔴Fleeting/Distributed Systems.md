# Distributed Systems

## Introduction

- Systems of many computers cooperating, to achieve some common goal
- Reasons to build such a system
	- parallelism - achieve higher performance
	- fault tolerance - be safe against one part failing
- Scalability
	- adding more resources to one point typically moves the bottleneck somewhere else
- Fault Tolerance
	- With many computers, rare failure cases get way more likely -> something is always broken
	- Availability - continuing to provide a service, even when something goes wrong
	- Recoverability - when somthing breaks and it is repaired, the service can continue as if nothing happens
- [[Consistency]] 
	- What does it mean to call operations like put and get - not clear under replication, caching, etc
	- weak or strong consistency - strong is most of the time very expensive to implement
- Example Systems: [[Map Reduce]], [[The Google File System]]

---

Origin: 
References: [[Consistency]], [[Parallel Computing Index]]
Tags: 
Created: 08.12.2026

