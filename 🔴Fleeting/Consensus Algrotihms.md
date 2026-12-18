# Consensus Algrotihms

## Introduction

- typically they come up on the topic of [[Primary-Backup Replication#Replicated State Machines]]
	- they typically have a replicated log of commands, that are executed in sequence by each server
- they are a way for a distributed system to keep the replicated log [[Consistency|consistent]] under failure
- only once commands are properly replicated, they are executed and output is sent to clients
- the most common ones are Paxos and [[Raft]]

## Typical properties

- they ensure *safety* - never returning incorrect results und [[Failure Conditions#Non-Byzantine Conditions]] including delays, partitions, duplication, reordering, etc
- they are *available* as long as the majority of servers is functioning and can communicate with each other and clients
- they do not depend on timing - faulty clocks or extreme delays can only result in availability loss
- in the common case, a command can execute once the majority of servers has responded - they do not depend on a slow minority of servers

---

Origin: 
References: [[Primary-Backup Replication]], [[Distributed Systems]], [[Raft]]
Tags: 
Created: 15.12.2026

