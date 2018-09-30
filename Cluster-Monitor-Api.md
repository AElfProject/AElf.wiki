### Chain  
1. Get the state of all chain(require k8s)  
    * url:/api/chain/list
    * method:GET
    * response:  
    ```
      {
        "code": 0, 
        "msg": "string",
        "data": [
          {
            "chainId": "string",
            "status": "string",
            "createTime": "2018-09-27T07:55:03.512Z"
          }
        ]
      }
    ```
2. Deploy main chain(require k8s)
    * url:/api/chain
    * method:POST
    * parameters:
    ```
      {
        "accountPassword": "string",
        "miners": [
          "string"
        ],
        "dbArg": {
          "type": "string",
          "port": 0
        },
        "lighthouseArg": {
          "isCluster": true
        },
        "workArg": {
          "workerCount": 0,
          "actorCount": 0,
          "concurrencyLevel": 0
        },
        "launcherArg": {
          "isConsensusInfoGenerator": true,
          "bootnodes": [
            "string"
          ]
        }
      }
    ```
    * response:
    ```
      {
        "code": 0,
        "msg": "string",
        "data": [
          {
            "chainId": "string",
            "status": "string",
            "createTime": "2018-09-27T07:55:03.512Z"
          }
        ]
      }
    ```
3. Remove main chain(require k8s)
    * url:/api/chain/{chainId}
    * method:DELETE
    * response:
    ```
    {
      "code": 0,
      "msg": "string"
    }
    ```
### SideChain
1. Deploy side chain(require k8s)
    * url:/api/sidechain/{chainId}
    * method:POST
    * parameters:
    ```
      {
        "accountPassword": "string",
        "miners": [
          "string"
        ],
        "dbArg": {
          "type": "string",
          "port": 0
        },
        "lighthouseArg": {
          "isCluster": true
        },
        "workArg": {
          "workerCount": 0,
          "actorCount": 0,
          "concurrencyLevel": 0
        },
        "launcherArg": {
          "isConsensusInfoGenerator": true,
          "bootnodes": [
            "string"
          ]
        }
      }
    ```
    * response:
    ```
      {
        "code": 0,
        "msg": "string",
        "data": [
          {
            "chainId": "string",
            "status": "string",
            "createTime": "2018-09-27T07:55:03.512Z"
          }
        ]
      }
    ```
2. Remove side chain(require k8s)
    * url:/api/sidechain/{chainId}
    * method:DELETE
    * response:
    ```
    {
      "code": 0,
      "msg": "string"
    }
    ```
### Launcher
1. Get the state of all launcher(require k8s)
    * url:/api/launcher/list/{chainId}
    * method:GET
    * response:
    ```
      {
        "code": 0,
        "msg": "string",
        "data": [
          {
            "nameSpace": "string",
            "name": "string",
            "status": "string",
            "createTime": "2018-09-27T08:39:51.213Z"
          }
        ]
      }
    ```
### Lighthouse
1. Get the state of all lighthouse(require k8s)
    * url:/api/lighthouse/list/{chainId}
    * method:GET
    * response:
    ```
      {
        "code": 0,
        "msg": "string",
        "data": [
          {
            "nameSpace": "string",
            "name": "string",
            "status": "string",
            "createTime": "2018-09-27T08:39:51.213Z"
          }
        ]
      }
    ```
### Worker
1. Get the state of all worker(require k8s)
    * url:/api/worker/list/{chainId}
    * method:GET
    * response:
    ```
      {
        "code": 0,
        "msg": "string",
        "data": [
          {
            "nameSpace": "string",
            "name": "string",
            "actorCount": 0,
            "status": "string",
            "createTime": "2018-09-27T08:39:51.213Z"
          }
        ]
      }
    ```
### Actor
1. Get the state of all actor
    * url:/api/actor/state/{chainId}
    * method:GET
    * response:
    ```
      {
        "code": 0,
        "msg": "string",
        "data": [
          {
            "roles": "string",
            "address": "string",
            "status": "string",
            "reachable": true,
            "clusterLeader": true,
            "roleLeader": true
          }
        ]
      }
    ```
### Network
1. Get the infomation of peers
    * url:/api/network/peers/{chainId}
    * method:GET
    * response:
    ```
      {
        "code": 0,
        "msg": "string",
        "data": {
          "auth": 0,
          "peers": [
            {
              "address": {
                "ipAddress": "string",
                "port": 0
              },
              "isBp": true
            }
          ]
        }
      }
    ```
2. Get the state of network pool
    * url:/api/network/pool/{chainId}
    * method:GET
    * response:
    ```
      {
        "code": 0,
        "msg": "string",
        "data": {
          "requestPoolSize": 0,
          "receivePoolSize": 0
        }
      }
    ```
3. Get the state history of network pool
    * url:/api/network/poolstatehistory/{chainId}
    * method:GET
    * response:
    ```
      {
        "code": 0,
        "msg": "string",
        "data": [
          {
            "time": "2018-09-27T08:57:43.147Z",
            "requestPoolSize": 0,
            "receivePoolSize": 0
          }
        ]
      }
    ```
### Node
1. Is the node alive
   * url:/api/node/isalive/{chainId}
   * method:GET
   * response:
   ```
     {
       "code": 0,
       "msg": "string",
       "data": true
     }
   ```
2. Is the node forked
    * url:/api/node/isforked/{chainId}
    * method:GET
    * response:
    ```
      {
        "code": 0,
        "msg": "string",
        "data": true
      }
    ```
3. Get the state history of node
    * url:/api/node/statehistory/{chainId}
    * method:GET
    * response:
    ```
      {
        "code": 0,
        "msg": "string",
        "data": [
            {
              "time": "2018-09-27T09:09:08.960Z",
              "isAlive": true,
              "isForked": true
            }
          ]
      }
    ```
### Transaction
1. Get the size of transaction pool
   * url:/api/transaction/poolsize/{chainId}
   * method:GET
   * response:
   ```
     {
       "code": 0,
       "msg": "string",
       "data": 0
     }
   ```
2. Get the size history of transaction pool
   * url:/api/transaction/poolsizehistory/{chainId}
   * method:GET
   * response:
   ```
     {
       "code": 0,
       "msg": "string",
       "data": [
         {
           "time": "2018-09-27T09:14:59.186Z",
           "size": 0
         }
       ]
     }
   ```