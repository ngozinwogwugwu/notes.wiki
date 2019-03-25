# Replication
When you scale a database out, it's normal to have some sort of combination of replication and partitioning. **Partitioning** (sharding) is when you split a big database up, and is discussed in chapter 6. **Replication** is when you keep a copy of the same database on two different nodes.

- **Replication**: keeping a copy of the same date on multiple machines that are connected by a network. Advantages:
  - *reduced latency*
  - *increased availability*
  - *increased read throughput*

Replication is easy when your data doesn't change over time, but in the case of most databases, it does. You can use different types of replication to handle the changes:
- single-leader
- multi-leader
- leaderless

You also have the choice between synchronous and asynchronous replication

## Table of contents
- [Single Leader Replication](#Single-Leader-Replication)
  - [Setting Up New Followers](#setting-up-new-followers)
  - [Handling Node Outages](#handling-node-outages)
  - [Replication Log Implementation](#replication-log-implementation)
  - [Replication Lag](#replication-lag)
- [Multi-Leader Replication](#Multi-Leader-Replication)
- [Leaderless Replication](#Maintainability)

## Single Leader Replication
- **replica**: a node that stores a copy of a database
- **Single Leader Replication** (also called master-slave replication, or active-passive replication): one replica gets designated as leader, and clients can only write to that replica. The leader replica sends write updates to follower replicas whenever a client writes to it. This is used for relational databases and distributed message brokers like Kafka or RabitMQ
- **Synchronous Replication**: leader waits until a follower responds before reporting success to a client
  - this way, the follower *always* has and up-to-date copy of the data
  - synchronous replication is suseptible to network faults. If a follower crashes, the whole system grinds to a halt
- **Asynchronous Replication**: Leader sends a write message without waiting for a response
  - way faster, but writes aren't guaranteed
  - advantage: leader node can continue operations regardless of follower node status
- **Semi-Synchronous Replication**: replication where only one follower is synchronous. If that follower isn't available, just send a synchronous write to the next node

### Setting Up New Followers
If you want to set up a new follower node, you can't just copy/paste the leader node. It's in flux, so you'd have to lock it. Here's how to spin up a new node without locking the database:
1. Make *periodic snapshots* of the database. In between snapshots, continuously write updates to *logs*. These logs should indicate which snapshots they correspond to.
2. Spin up a new node and copy the latest database snapshot to it.
3. Apply all the changes from the logfile to the node until it's up to date
4. All set! You can now start processing write requests from the leader node

### Handling Node Outages
Nodes fail all the time, sometimes as part of routine updates.

#### Follower Failure
If a follower fails, it's pretty easy to get it back online. If it has a *logfile*, it's easy to know the last transaction it received. Just request all of the transactions it missed until it's up to date.

#### Leader Failure
- **Failover**: Process for when a leader fails. One of the followers needs to be promoted to be the new leader, and if you automate this process, it happens in stages:
  1. *determine that the old leader has failed.* This is usually done with a timeout
  2. *choose a new leader*. This can be done a few different ways:
    - election process, or a *controller node* picks the new leader
    - whichever node is the most up-to-date
  3. reconfigure the system to use the new leader
    - You need to make sure that clients will send write requests to the new leader
    - The old leader needs to know that it's not the leader anymore

Things can go wrong during failover
- if asynchronous replication was being used, the old leader will need to discard all of the writes that it didn't pass on, so you lose some data.
- *discarding writes can be dangerous* if there's a chance that a separate storage system got the data. You'll have conflicting data
- **split brain**: a case where two nodes both think they're the leader
- Unnecessary failovers can cause more harm than good. For example, if a leader doesn't repond in time due to a load spike

### Replication Log Implementation
- **Statement-based Replication**: Just pass on the INSERT/UPDATE/DELETE statements.
  - not great if you're using any nondeterministic statements like NOW(), RAND(), or anything with side-effects
- **Write-Ahead Log Shipping**: Use the append-only log file that describes the database writes (either log segments or WAL)
  - drawback: This describes writes for that specific data structure. Prevents you from using follower nodes with any other database structure, which is something you want to do if you want the ability to make rolling updates
- **Logical Replication** (Row-based replication): use a *logical log* for replication, as opposed to a *physical log*
  - this represents updates for reach row, and allows the *replication log* to be decoupled from the leader's physical database, allows for flexibility
  - stores writes with *row granularity*
  - **data change capture**: when an external application parses your logical log
- **Trigger-based Replication**: You can use built-in trigger functions to replicate data when a row is updated
  - more flexible, but more prone to bugs. Also, more overhead


### Replication Lag

## Multi-Leader Replication

## Leaderless Replication