Developed a distributed key-value storage system in Java with primary-backup replication

Implemented automatic leader election, failure detection, and state synchronization using Apache ZooKeeper
ephemeral nodes and watches to achieve linearizability

Optimized concurrent client handling to achieve a throughput of 70k RPC/s, with datasets of over 1 million
key-value pairs
