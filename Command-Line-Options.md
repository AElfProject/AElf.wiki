```
dotnet AElf.Launcher.dll [options] [arguments...]

--node.host           The IP address this node is listening on
--node.port           The port this node is listening on 
--node.account        The account used by the node
--bootnodes           Assign bootnodes

--rpc.port            The port that the RPC server
--rpc.host            The port that the RPC server
--rpc.disable         Starts the node without exposing the RPC interface

--db.type             The type of database [redis/ssdb/keyvalue(in-memory)] 
--db.host             The IP address of database
--db.port             The port of database
--db.number           The number of database(Use by redis)

--chain.new           Create a new chain (Auto generate ChainInfo.json)

--mine.enable         To be a miner verification needed       
--dpos.generator      Is the one who will generate DPoS information

```