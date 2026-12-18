# Primary-Backup Replication

## Introduction

- a typical fault tolerance solution, where a backup server runs at the same time, to replace the primary one if it fails
	- both severs must have nearly the same state to be able to be replaced by each other
- approach 1: state-transfer -> send every state change (CPU, memory, IO devices) -> often unfeasable network usage
	- especially memory change might be a lot
- approach 2: state machine approach -> only send inputs, let the backup make the deterministic calculations itself
	- non-deterministc inputs (reading the time, user input, etc) must still be sent via the network to keep them in sync
	- only allows for single core simulation, since multi-core makes every memory access non-deterministic
	
## State-Transfer Approach

- Basic idea: keep replicas in sync by sending the whole state (or deltas) of the primary to the backup 
	- state can be the whole machine (RAM and registers) or more application level (the state of the application)
- State can be very big, so this is often relatively inefficient

## Replicated State Machines

- it is needed to capture all inputs (network client requests, disk reads, io devices) and all non-determinism (undefined behavior, instruction counter reads, exact instruction number of an interupt, ...)
	- all these events are logged and sent over a <mark style="background: #FFB86CA6;">logging chanel</mark> to the backup
- when syncing on the machine level, VMs are needed
	- they make it possible to capture all of the inputs and outputs
- only one of the machines produce outputs visible to the clients, the others are just dropped

- central <mark style="background: #FFB86CA6;">output requirement:</mark> if the backup ever takes over, it executes entirely consistent with all the outputs the primary has sent before failing
	- this means, the backup needs to have ackknowledged the log associated with the operation producing the output, before the output is actually send
	- output it is stalled until then
	- but the execution of the primary can actually continue, the output just can't be sent

---

Origin: 
References: 
Tags: 
Created: 13.12.2026

