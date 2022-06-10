## This is a project to study how CRDTs and databases work. 

### Proposal:

The project consists of multiple parts:
- **Storage Engine**, begins with Key-Value like store that can be extended to tables in future
- **CRDT Arbitration**, the mechanism for syncing data between nodes
- **Client API**, the pack of functions allowing connect from outside
- **Server Wrapper**, some runner and APIs (might be GRPC) that allows host in servers and communicate between nodes
- **Dart SDK**, the package in dart that can be used in Flutter 