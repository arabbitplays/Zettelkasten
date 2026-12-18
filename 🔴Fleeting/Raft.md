# Raft

## Introduction

- one of the most common [[Consensus Algrotihms]]
- developed for simplicity and understandability, since they are notoriously hard to understand
- decomposes the problem into independent subproblems
	- leader election - a single leader must be chosen, responsible for coordinating, when the existing one fails
	- log replication - the leader accepts log entries from clients, relicates them and forces replicas to agree with its log
	- safety - if any server has applied a log entry at some index, no other server may apply another entry at the same index
	- bonus: membership changes and log compaction

## Basics

- each server is either <mark style="background: #FFB86CA6;">leader</mark>, <mark style="background: #FFB86CA6;">follower</mark> or <mark style="background: #FFB86CA6;">candidate</mark>
	- in normal operation, one leader exists, the rest are followers
	- followers are passive and issue no requests, they only respond
	- client requests are all redirected to the leader
- time is divided into <mark style="background: #FFB86CA6;">terms</mark> with a unique interger id and undefined lengths
	- is begins with an <mark style="background: #FFB86CA6;">election</mark>, where candidates try to become leader
		- when one leader is chosen, it is the leader for the whole term
		- split votes can cause the election to fail, in which case a new one is started
	- term numbers are used as a logical clock to detect obsolete information or stale leaders
		- requests with  lower term numbers are rejected
		- if a server detects its term is stale, it reverts to the follower state
- the algorithm uses RPCs to communicate
	- <mark style="background: #FFB86CA6;">RequestVote</mark> is used by candidates during elections
	- <mark style="background: #FFB86CA6;">AppendEntries</mark> is used by leaders to replicate log entries 
		- they are also used as a heartbeat (when sent with no entries)
	- they are retried if no response is issued in a timely manner

## Leader Election

- leaders send regular heartbeats -> if a follower does not receive one for longer than the <mark style="background: #FFB86CA6;">election timeout</mark>, it assumes there is no leader and starts an election
- it increments its term, becomes condidate, votes for itself, sends out RequestVote to all other servers and waits for one of three outcomes
	1. it wins the election
		- it wins once it gets a vote from the majority of other servers -> this ensures only one is elected
		- each server only votes once per term for the first candidate from which it receives a RequestVote
		 - if the candidate becomes leader, it sends out heartbeats to establish itself as leader and prevent more elections
	2. another server becomes leader
		- if it receives a heartbeat with the same or higher term, it goes back to follower
	3. a period of time goes by without a winner
		- if too many followers become candidates, they could split the votes to much
		- they timeout and start a new round of election by incrementing their term
		- the timeout is randomized (e.g. 150-300ms) so that split votes do not repeat
			- the first one to timeout starts the new round first and becomes leader in the next election

## Log Replication

- the leader serves all requests (containing a new command for the replicated state machine) from clients
	- it appends the command to its log and sends out AppendEntry to all other servers
	- once the entry is safely replicated, it executes the command and answers the client
	- it retries the RPC to all the servers, even when the client has been answered
- each log entry has 
	- an index (position in the log)
	- the term number when they were received by the leader (used to find inconsistencies)
	- the command associated with it
- when an entry it is applied to the state machine, the log entry is called <mark style="background: #FFB86CA6;">commited</mark>
	- this happens when it was replicated on the majority of servers
	- this gurantees, that the entry is durable and is eventually executed on every server
	- this also commits all previous uncommited entries (by other leaders)
	- the leader sends its last commited index, so other servers find out which entries to commit
- if the logs become inconsistent (because the leader or some followers failed), the new leader enforces its own log on all followers
	- it adds the index and term of the last entry (prevLogTerm and prevLogEntry) before the ones it sends in the AppendEntries request 
		- if followers dont have an entry matching both this index and term, it rejects the request 
		- the leader then retries with the entry before that, moving back in the log until they find a log entry where they agree
			- to achieve this, the leader tracks a nextIndex, the next entry to send to the server (starts at last log entry + 1, then decreases if requests fail)
		- if a common entry is found, the follower overwrites all entries after that by the entries it receives from the leader
- all of this results in two invariants:
	- <mark style="background: #D2B3FFA6;">all entries in different logs with the same index and term store the same command</mark>
		- since a leader creates at most one entry per index and term and they never move position
	- <mark style="background: #D2B3FFA6;">if two entries in different logs have the same index and term, the logs are identical for all preceeding entries</mark>
		- follows inductively by followers rejecting request if they can not find the prevLogTerm and -Index 

## Safety

- the descirbed mechanism for leader election and log replication are not sufficient to ensure consistency of commited entries
	- e.g a follower could be unavailable while entries are commited and the become leader, overwriting the commited entries

### Election Restriction

- raft ensures, that an elected leader has all the commited entries from previous terms
- a candidate must contact the majority of servers to win the election
	- and each commited entry is present in the majority of servers
	- this means one of the contacted servers must have the last commited entry
- candidates send their last log index and term, which is used by voters to determine which log is more "up-to-date"
	- if the log of the voter is more up-to-date, it denies the vote -> the winning candidates log is at least as up-to-date as all voters -> is has all commited entries
- <mark style="background: #FFB86CA6;">up-to-date</mark> is defined by comparing the last log index and term
	- if the terms are different, the log with higher term is more up-to-date
	- if the terms are the same, the longer log is more up-to-date

### Commiting Entries from Previous Terms

- normally, a leader can commit and entry once it is replicated on the majority of servers
- this rule breaks for entries of previous terms
	- it is possible, that and entry of a previous is replicated on the majority of servers but has not been commited yet (and could thus be overwritten)
- to dodge this problem, leaders only commit entries from previous terms once they have can commit an entry from their own term
	- and thus they indirectly commit the previous entries

--- 

Origin: 
References: [[Distributed Systems]]
Tags: 
Created: 15.12.2026

