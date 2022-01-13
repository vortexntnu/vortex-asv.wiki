# Vortex-ASV installation
## Prerequisites
* Docker
* 

## Installation (docker)
## 1. Installation ##
Install Docker and docker-compose:  
```bash
sudo apt-get update && sudo apt-get install apt-transport-https ca-certificates curl gnupg lsb-release
```

```bash
 curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

```bash
sudo apt-get update && sudo apt-get install docker-ce docker-ce-cli containerd.io
```

```bash
 sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```

```bash
sudo chmod +x /usr/local/bin/docker-compose
```

```bash
sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
```

## Set up ROS workspace
1. creating a workspace:
	```bash
	mkdir -p ~/asv_ws/src && cd ~/asv_ws
	```

## Step 2: Download the required repositories and dependencies

1. Enter the folder where you want to clone the repository:
	```bash
	 cd ~/asv_ws/src
	```

2. Clone the main repository: 
	```bash
	  git clone https://github.com/vortexntnu/Vortex-ASV.git
	```

3. Enter the main repo
	```
	cd Vortex-ASV
	```


4. Fetch the other required repositories
	```
	cd ~/vortex_ws/src
	sudo vcs import --skip-existing --input Vortex-ASV/dependencies.repos
	```

## Build and source the workspace

1. Build the workspace:
	```bash
	cd ~/asv_ws
        source /opt/ros/noetic/setup.bash
	catkin build
	```
	
2. Add automatic sourcing of the workspace when opening a terminal window:
	```bash
	echo "source ~/asv_ws/devel/setup.bash" >> ~/.bashrc
	```

