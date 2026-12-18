# Failure Conditions

## Introduction

- types of failures that can happen in [[Distributed Systems]]
- influence the types of design choices for the system and the level of safety it provides

### Non-Byzantine Conditions

- all failures, where nodes of the system fail in a benign way
- for example:
	- **fail-stop fault** - the machine stops working all together 
		- this can also be a network error, where the physical machine continues working but is not reachable anymore
		- power failure, network switch breaks, etc
	- **fail-stuck fault** - the machine is in a state, where observers consitently see a failure state
		- disk full on a sotrage system, etc
- classic consensus algorithms like Paxos and [[Raft]] build on these assumptions

### Byzantine Conditions

- includes also malicious failures where machines are still working but produce false outputs 
	- involuntary faults like hardware errors giving a wrong result of an operation
	- voluntary faults where a node trys to cheat or manipulate the system
	- the state that is reported to different observers may also vary, giving an incosistent view on the state of the node
- public peer-to-peer networks like blockchains build on these assumptions

---

Origin: 
References: 
Tags: 
Created: 15.12.2026

