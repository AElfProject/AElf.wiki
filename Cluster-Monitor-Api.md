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

