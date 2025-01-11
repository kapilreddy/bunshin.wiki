![Architecture](https://rawgithub.com/kapilreddy/bunshin/gh-pages/images/arch.svg "Bunshin Architecture")

App servers use bunshin to request cache data from redis servers listed. A server with REST API can be easily written that can be consumed by APP servers.


## Evolution

How bunshin evolved through multiple versions.

### Version 0
A single machine used as a cache. All servers request content from this single server. Bandwidth quickly becomes a bottleneck.

#### Write
- Store data to a redis key

#### Read
- Read data from a redis key

### Version 1 (Consistent hashing)
Consistent hashing is used to distribute cache keys across multiple redis servers. Hotspots are created for keys with more traffic.

#### Write
- For a key get a server from ring
- Store data to the key and the selected server

#### Read
- For a key get a server from ring
- Read data from the key and the selected server

### Version 2 (Consistent hashing)
More than one nodes are selected using consistent hashing for storing data. One node is selected out of n nodes for serving data. While this solves hotspots this creates a new problem related to replication. The data on each node can be inconsistent due to some failed writes. This can lead to non-monotonic read.

#### Write
- For a key get servers from ring
- Store data to the key and the selected servers

#### Read
- For a key get a server from ring
- Read data from the key and one of the selected servers

### Version 3 (Consistent hashing, LWW register CRDT, repair on read)
A LWW (Last writer wins) register is used to store data. Monotonically increasing numbers are used to decide latest data. Let's call it id. Ids are fetched from each server for the key. Server with latest ids are 'in sync servers' and one of it used to serve data. In an asynchronous thread out of sync servers are repaired.

#### Write
- For a key get servers from ring
- Store id and data to the key and the selected servers. Id and data are stored in seperate keys. For multiple writes with different ids data is overwritten.

#### Read
- For a key get a servers from ring
- Fetch ids from all the servers
- Select one of the servers with latest id
- Read data from the key and one of the selected servers
- *Async* - Repair data on all the servers without latest id using data read in last step

### Version 4 (Consistent hashing, G-SET CRDT, repair on read)
For concurrent writes to the same key data can be destroyed non-deterministically. To avoid this use G-SET CRDT. Now each write stored and while serving latest id is served.

#### Write
- For a key get servers from ring
- Store id and data to the key and the selected servers. Id and data are stored in seperate keys. For multiple writes with different ids all data is stored.

#### Read
- For a key get a servers from ring
- Fetch ids from all the servers
- Select one of the servers with latest id
- Read data from the key and one of the selected servers
- *Async* - Repair data on all the servers without latest id using data read in last step

### Version 5 (Consistent hashing, G-SET CRDT, repair on read)
While G-SET avoids loosing data non-deterministcally. Now there is explosion of ids for each key. On write older ids than current id are cleaned.

#### Write
- For a key get servers from ring
- Store id and data to the key and the selected servers. Id and data are stored in seperate keys. For multiple writes with different ids all data is stored. Data with id older than provided id is cleaned.

#### Read
- For a key get a servers from ring
- Fetch ids from all the servers
- Select one of the servers with latest id
- Read data from the key and one of the selected servers
- *Async* - Repair data on all the servers without latest id using data read in last step
