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
     dotnet AElf.Monitor.dll --rpc.host 127.0.0.1 --rpc.port 9099