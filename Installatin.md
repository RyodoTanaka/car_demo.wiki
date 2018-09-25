# 1. Docker install
The procedure of installation of docker is same as following tutorial.  
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04

# 2. nvidia-docker install
!! The installation method on official tutorial `nvidia-docker2` **DOES NOT WORKS** !!  
So, please use following procedure to install `nvidia-docker` and `nvidia-modprobe`.  
To see the ERROR details, go to following link.  
https://github.com/osrf/car_demo/issues/36

### Installation
Just use `apt` command to install them.
```bash
$ sudo apt install nvidia-docker
$ sudo apt install nvidia-modprobe
```

# 3. build car_demo package
### Git clone the `car_demo` package
```bash
$ cd <catkin_ws>/src
$ git clone https://github.com/RyodoTanaka/car_demo.git
$ cd car_demo
$ git checkout feature/car_demo_interface
```

### Run build script
```bash
$ cd <catkin_ws>/src/car_demo
$ source build.bash
```

# 4. Compile the original package & setup
### Compile the original package
```bash
$ cd <catkin_ws>
$ catkin build prius_msgs prius_msg_converter
```

### Setup
```bash
$ cd <catkin_ws>
$ source devel/setup.bash
```
