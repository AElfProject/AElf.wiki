### **Deploy monitor component**
* Deploy monitor service
  1. Set the actor config file(actor.json)  
     Copy to configuration folder from the code directory and adjust the following configuration according to the local hardware situation:
     ```     
     {
       // monitor ip address
       "HostName": "127.0.0.1",
       // monitor port
       "Port": 32561,
       // lighthouse ip address, port
       "Seeds": [
       {
       "HostName": "192.168.100.1",
       "Port": 4053
       }
       ],
       "SingleHoconFile": "single.hocon"
       "MasterHoconFile": "master.hocon"
       "WorkerHoconFile": "worker.hocon",
       "LighthouseHoconFile": "lighthouse.hocon",
       "MonitorHoconFile": "monitor.hocon"
     }
     ```
  2. Run monitor service
     ```
     dotnet AElf.Monitor.dll --rpc.host 127.0.0.1 --rpc.port 9099
     ```
* Deploy management website
  1. Install InfluxDB
  2. Create database
     ```
     create database "<chainId>"
     ```
  3. Set the monitor database config file(monitor-database.json)  
     Copy to configuration folder from the code directory and adjust the following configuration according to the local situation:
     ```
     {
       // InfluxDB url
       "Url": "http://localhost:8086",
       // InfluxDB username
       "Username": "root",
       // InfluxDB password
       "Password": "root"
     }
     ```
  4. Set the management config file(management.json)  
     ```
     {
       //cluster management type:”k8s” or empty
       "DeployType":"k8s",
       //whether authentication is enabled
       "Authentication":false,
       // api authentication sign timeout(minutes)
       "SignTimeout":5,
       // recording data interval(seconds)
       "MonitoringInterval":15
     }
     ```
  5. If you enable authentication,you should set apikey config file(api-key.json)  
     ```
     {
       "ChainKeys":{“<chainId>”:”<chainApiKey>”}
     }
     ```
  6. Set the service url config file(service-url.json)  
     ```
     {
       "ServiceUrls":{
         "<chainId>": {
           // node rpc address
           "RpcAddress": "http://127.0.0.1:1234",
           // monitor service rpc address
           "MonitorRpcAddress": "http://127.0.0.1:9099"
         }
       }
     }
  7. Run management website  
     ```
     dotnet AElf.Management.Website.dll
     ```
  * Api help: http://0.0.0.0:9090/help
  * We use Influxdb to store monitoring data, you can use third-party metrics dashboard  to display data, like grafana(https://github.com/grafana/grafana)。