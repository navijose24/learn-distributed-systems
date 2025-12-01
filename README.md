

# **Distributed Computing**

This repository contains structured notes, explanations, and minimal examples related to the core concepts of Distributed Computing. The goal is to maintain a clear and concise reference for understanding distributed system fundamentals, algorithms, and design principles.

---

## **Overview**

Distributed Computing focuses on systems where multiple autonomous computers communicate and coordinate to achieve a common goal. This repository documents essential concepts including system models, communication, synchronization, fault tolerance, coordination mechanisms, consensus, and distributed file systems.

---

## **Topics Covered**

### **Distributed Systems Fundamentals**

* Definition, characteristics, and motivation
* Communication primitives and network models
* Challenges, design issues, and application domains
* Distributed program model and global states
* Cuts, events, and causal relationships

### **Logical Time & Coordination**

* Logical clocks: scalar and vector
* Ordering of events
* Leader election algorithms (Bully, Ring)
* Global state recording (Chandy–Lamport algorithm)
* Termination detection approaches

### **Mutual Exclusion & Deadlock**

* Requirements of distributed mutual exclusion
* Message-passing algorithms (Lamport, Ricart–Agrawala)
* Quorum-based mutual exclusion (Maekawa)
* Token-based approaches (Suzuki–Kasami)
* Deadlock models, detection strategies, and challenges

### **Shared Memory & Failure Recovery**

* Distributed shared memory abstraction and advantages
* Shared-memory mutual exclusion (Lamport's Bakery algorithm)
* Checkpointing and rollback recovery
* Consistent/inconsistent states and message classifications
* Log-based recovery techniques

### **Consensus & Distributed File Systems**

* Agreement problems and assumptions
* Byzantine agreement and fault models
* Consensus under crash failures (synchronous systems)
* File service architectures
* Case studies: NFS, AFS, GFS

---

## **Purpose of This Repository**

* Build a clean technical reference 
* Provide simplified explanations of complex distributed algorithms
* Serve as a base for adding diagrams, code snippets, and notes as the course progresses

---

