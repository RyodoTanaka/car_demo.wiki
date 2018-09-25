# 1. Check to RUN
!! You need to set the ENVIRONMENT ARGUMENTS related to ROS to run roscore on your local PC and run `car_demo` packages on docker. !!
### Check the docker status
First of all, you need to check the docker service is running.  
To check that, run following command, and check there is `docker0` interface.
```bash
$ ifconfig
```
If the docker service is working, you can see following information.
```bash
docker0   Link encap:Ethernet  HWaddr 02:42:ca:89:b2:63  
          inet addr:172.17.0.1  Bcast:172.17.255.255  Mask:255.255.0.0
          inet6 addr: fe80::42:caff:fe89:b263/64 Scope:Link
          UP BROADCAST MULTICAST  MTU:1500  Metric:1
          RX packets:806422 errors:0 dropped:0 overruns:0 frame:0
          TX packets:771660 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:576040627 (576.0 MB)  TX bytes:73877470 (73.8 MB)
```
If you could not see the `docker0` interface, it means the docker service is not running.  
So, restart the docker service by following command.
```bash
$ sudo service docker restart
```
Then, you should be able to check the `docker0` interface.  

### Export ENVIRONMENT ARGUMENTS
Export environment arguments by following command
```bash
$ export ROS_MASTER_URI=http://<Your docker0 interface ip>:11311
$ export ROS_HOST_NAME=<Your docker0 interface ip>
$ export ROS_IP=<Your docker0 interface ip>
```
This export command should be run in each terminals.  
That is really annoying.  
So, write them into `.bashrc` is recommended.

# 2. Run roscore
After exporting the environment arguments, run the `roscore`.
```bash
$ roscore
```

# 3. Run the `car_demo`
After exporting the environment arguments, type following commands.
```bash
$ cd <catkin_ws>/src/car_demo
$ source run_demo.bash
```
Then, the Gazebo & Rviz program will start, and you can check all topics from your local IP terminals (Of course, you need to export environment arguments on each terminals.).
