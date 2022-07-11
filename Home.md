## This is a project to study how CRDTs and databases work. 

### Proposal:

The project consists of multiple parts:
- **Storage Engine**, begins with Key-Value like store that can be extended to tables in the future
- **CRDT Arbitration**, the mechanism for syncing data between nodes
- **Client API**, the pack of functions allowing connect from outside
- **Server Wrapper**, some runner and APIs (might be GRPC) that allows to host in as a server and to communicate between nodes
- **Dart SDK**, the package written in Dart that can be used in Flutter 

**0.0.1** (Proof Of Work):

This version is not required to be safe, just need to have enough functionality to prove the full work circle.

Able to:
- Set an integer value
- Get an integer value by key
- Resolve a concurrent update without conflict
- Resolve a concurrent update with conflict (Last-Write-Win)
- Communicate locally
- Run in mobile app in Flutter (both iOS and Android) and get/set integer values 


**Storage Engine**
internal methods:

`getLog(): Log[]` - return all log records

`writeLog(Log[])` - write all log records

`getValues(): Value[]` - get all values

`writeValues(Log[])` - write all values







