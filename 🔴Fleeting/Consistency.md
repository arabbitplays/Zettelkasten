# Consistency

## Introduction

- central concept for replicated systems
- <mark style="background: #FFB86CA6;">strong consistency</mark> means that a client sees the same result, independent of which replica it talks to
	- so for a client it looks like it talks to a non-replicated server (nothing "weird" happens)
	- to achieve this, a lot of overheap and chitchat is needed
- alternatively, some weaker consistency requirements can be applied to achieve higher performance (see [[The Google File System|GFS]] for an example)

---

Origin: 
References: 
Tags: 
Created: 13.12.2026

