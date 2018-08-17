# General configuration
Because the main branch is under development, some of the concurrency benchmark functions may be affected. It is recommended to use the following branch for testing:

https://github.com/AElfProject/AElf/tree/benchmark

## Overall
 * The recommended operating system is Ubuntu Server 16.04, it's also the official env

## Dependencies
* Protobuf
  * Install from: https://github.com/google/protobuf/releases (AELf uses version is v3.6.0)
* Redis
  * Install from: https://redis.io/download
* twemproxy
  * Install from: https://github.com/twitter/twemproxy

## Compilation of codes
  * Clone of the latest dev branch code for aelf
    ```
    git clone https://github.com/AElfProject/AElf.git aelf
    ```
  * Go to the code directory and generate the code
    ```
    cd aelf
     dotnet publish --configuration Release -o /temp/aelf
    ```

## Configuration file directory
  * mac/linux (replace user): 
    ```
    /Users/<user>/.local/share/aelf/config
    ```
  * windows (replace user):
    ```
    C:\Users\<user>\AppData\Local\aelf\config
    ```

## Database setup
  * Extract the default database configuration file from the code directory (aelf/config/database.json), copy to configuration file directory and modify appropriately:
    ```
    { 
      "Type": "redis",
      "Host": "127.0.0.1",
      "Port": 6379 
     }
    ```
    The "Type" field is the database type, you can choose from the following values: inmemory, redis, ssdb.

# Concurrency Benchmark
## Running benchmark program on Single server mode
  * Extract the parallel processing default configuration file from the code directory (aelf/config/actor.json), copy to configuration file directory and adjust the following 4 configurations according to the local hardware:
    ```
    { 
      // Whether it is on cluster mode?
      "IsCluster": false,
      "HostName": "127.0.0.1",
      "Port": 0,
      // Define the quantity of the grouped transactions under worker, recommended to have the same value as the native CPU core
      "ActorCount": 8, // Note: In the old version this key is WorkerCount
      // Run Benchmark program
      "Benchmark":true,
      // Maximum value of grouped transactions, >= WorkerCount
      "ConcurrencyLevel": 16,
      "Seeds": [
    {
      "HostName": "127.0.0.1",
      "Port": 32551
     }
     ],
     "SingleHoconFile": "single.hocon",
     "MasterHoconFile": "master.hocon",
     "WorkerHoconFile": "worker.hocon",
     "ManagerHoconFile": "manager.hocon" 
    }
    ```
  * Set the database configuration file
  * Run the benchmark program
    ```
    dotnet AElf.Benchmark.dll -n 8000 --grouprange 80 80 --repeattime 5
    Parameters：                 
    -n    Total transactions
    --grouprange  range
    --repeattime  time
    ```

## Running benchmark program on Cluster mode
  * Run ConcurrencyManager
    ```
    dotnet AElf.Concurrency.Manager.dll --actor.host 192.168.100.1 --actor.port 4053
    Parameters：
    --actor.host : manager ip address
    --actor.port : manager port
    ```
  * Run ConcurrencyWorker
    * Extract the parallel processing default configuration file from the code directory (aelf/config/actor.json), copy to configuration file from the code directory and adjust the following configuration according to the local hardware situation:
      ```
      {
        // Whether it is on cluster mode?
        "IsCluster": true,
        // Worker ip address
        "HostName": "127.0.0.1",
        // Worker port
        "Port": 32551,
        // Define the quantity of the grouped transactions under worker, recommended to have the same value as the native CPU core
        "ActorCount": 8,
        // Run Benchmark program
        "Benchmark":true,
        // Maximum value of grouped transactions, >= WorkerCount*Worker 
       "ConcurrencyLevel": 16,
        // Manager ip address, port
        "Seeds": [
               { 
      "HostName": "192.168.100.1",
       "Port": 4053 
                }
        ],
       "SingleHoconFile": "single.hocon",
       "MasterHoconFile": "master.hocon",
       "WorkerHoconFile": "worker.hocon",
       "ManagerHoconFile": "manager.hocon"
       }
      ```
    * Set the database configuration file
    * Run Worker
      ```
      dotnet AElf.Concurrency.Worker.dll --actor.port 32551
      Parameters：
      --actor.port : worker port
      ```
    * If the Worker receives a welcome message from the Manager, it indicates that the Worker has successfully joined the cluster
    * Depending on the environment, you can run more workers on this server or on another server

  * Run Benchmark:
    * Extract the parallel processing default configuration file from the code directory (aelf/config/actor.json), copy to configuration file from the code directory and adjust the following configuration according to the local hardware situation:

      ```
      {
          // Whether it is on cluster mode?
          "IsCluster": true,
          // Worker ip address
          "HostName": "127.0.0.1",
          // Worker port
          "Port": 32551,
          // Define the quantity of the grouped transactions under worker, value equal to Worker
          "ActorCount": 8,
          // Run Benchmark program
          "Benchmark":true,
          // Maximum value of grouped transactions, >= WorkerCount*Worker 
          "ConcurrencyLevel": 16,
          // Manager ip address, port
          "Seeds": [
         {
         "HostName": "192.168.100.1",
          "Port": 4053
               }
         ],
        "SingleHoconFile": "single.hocon"
        "MasterHoconFile": "master.hocon"
        "WorkerHoconFile": "worker.hocon",
        "ManagerHoconFile": "manager.hocon" 
      } 
      ```
    * Set the database configuration file
    * Run Benchmark program
      ```
      dotnet AElf.Benchmark.dll -n 8000 --grouprange 80 80 --repeattime 5
      Parameter： 
      -n : Total transactions
      --grouprange range
      --repeattime time
      ```


## Notes
  * The above is a configuration example, just to explain how to run the benchmark. Benchmark parameters can be determined according to the specific environment, for example: -n transaction count, --grouprange, the best practices is set the group count the same as your environment Actor count (Total actor count = Total worker count * actor count set in actor.json). eg. 5(server) * 4(worker count) * 16(actor count) = 320, the transaction count set 320000