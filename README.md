# CloudSim 3.0.3 SJF Simulation Output

Running `SJFSimulation` sorts the incoming cloudlets by ascending length (`10000`, `20000`, `30000`, `40000`) and dispatches them in round-robin order across the two VMs (`VM 0` and `VM 1`).

## Simulation Output

```text
Starting SJFSimulation...
Initialising...
Starting CloudSim version 3.0
Datacenter_0 is starting...
Broker is starting...
Entities started.
0.0: Broker: Cloud Resource List received with 1 resource(s)
0.0: Broker: Trying to Create VM #0 in Datacenter_0
0.0: Broker: Trying to Create VM #1 in Datacenter_0
0.1: Broker: VM #0 has been created in Datacenter #2, Host #0
0.1: Broker: VM #1 has been created in Datacenter #2, Host #0
0.1: Broker: Sending cloudlet 1 to VM #0
0.1: Broker: Sending cloudlet 3 to VM #1
0.1: Broker: Sending cloudlet 2 to VM #0
0.1: Broker: Sending cloudlet 0 to VM #1
10.1: Broker: Cloudlet 1 received
20.1: Broker: Cloudlet 3 received
40.1: Broker: Cloudlet 2 received
60.1: Broker: Cloudlet 0 received
60.1: Broker: All Cloudlets executed. Finishing...
60.1: Broker: Destroying VM #0
60.1: Broker: Destroying VM #1
Broker is shutting down...
Simulation: No more future events
CloudInformationService: Notify all CloudSim entities for shutting down.
Datacenter_0 is shutting down...
Broker is shutting down...
Simulation completed.

========== OUTPUT ==========
Cloudlet ID    STATUS    Data center ID    VM ID    Time      Start Time    Finish Time
    1          SUCCESS        2              0      10.00        0.10          10.10
    3          SUCCESS        2              1      20.00        0.10          20.10
    2          SUCCESS        2              0      30.00       10.10          40.10
    0          SUCCESS        2              1      40.00       20.10          60.10
SJFSimulation finished!
