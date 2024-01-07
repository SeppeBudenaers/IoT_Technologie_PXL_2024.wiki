# SSH

## Logging into Pi via SSH

```cmd
ssh [user]@[Ip of the device]
```
## Authorizing Dev PC key 

```cmd
sudo mkdir /home/[user]/.ssh && sudo touch /home/[user]/.ssh/authorized_keys && sudo nano /home/[user]/.ssh/authorized_keys
```

## SSH login only

1. **Edit the SSH configuration file**

	```cmd
	sudo nano /etc/ssh/sshd_config
	```

2. Look for the following line in the configuration file:
   ```Bash
   #PasswordAuthentication yes
   ```

   Uncomment and modify it to:

   ```Bash
   PasswordAuthentication no
   ```

3. **Restart the SSH service**

   ```cmd
   sudo systemctl restart ssh
   ```

# SPI

## Enabling spi for the Pi

1. **Open the Raspberry Pi Configuration Tool**

   ```cmd
   sudo raspi-config
   ```

2. **Navigate to Interfacing Options**

3. **Select SPI and Enable SPI** 

4. Reboot
   ```cmd
   sudo reboot
   ```

# Docker
## Installing docker 
```bash
## Installing docker 
for pkg in docker.io docker-doc docker-compose podman-docker containerd runc; do sudo apt-get remove $pkg; done
#
 Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/raspbian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Set up Docker's APT repository:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/raspbian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
#installing the docker
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
> *Reboot before next step*
## Logging into docker 
### Generating access tokens
Login on docker hub. Navigate to `my Account -> security` and click on New Access token. Give it a name and generate it.
### Login in on IoT device
```cmd
docker login -u [Username(docker)] -p [Access token(docker)]
```
## Dockerscript to pull and run the IoT application
Use our [dockerscript](../App/DockerScript.sh) to easly pull & run dockers 
```cmd
./dockerscript.sh + [tags]
```
> for [Help](https://github.com/SeppeBudenaers/IoT_Technologie_PXL_2024/wiki/How-to-use#how-to-use-the-bash-script)

# Auto update 

## Creating bash script to automatically update

```Bash
sudo bash -c 'echo -e "#!/bin/bash\n\ndockerTag=\"latest\"\nbDockerrun=0\nHelp()\n{\n   # Display Help\n   echo \"These are the functions in this script\"\n   echo\n   echo \"Syntax: scriptTemplate [-h|t|p|r]\"\n   echo \"options:\"\n   echo \"h     Print this Help.\"\n   echo \"t     Enter a tag for the monsterseppe/iot: docker.\"\n   echo \"p     Pull the docker.\"\n   echo \"r     Run the docker.\"\n   echo \"u     Update the docker\"\n   echo\n}\n\nPullDocker() {\n    echo \"Pulling docker monsterseppe/iot:\$dockerTag\"\n    docker pull monsterseppe/iot:\$dockerTag\n}\n\nCheckContainerID(){\ncontainer_id=\$(docker ps --filter \"ancestor=monsterseppe/iot:\$dockerTag\" --format \"{{.ID}}\")\n}\n\nStopDocker(){\n    if [ -n \"\$container_id\" ]; then\n        echo \"stopping container with id: \$container_id\"\n        docker stop \$container_id\n    fi\n}\n\nUpdateDocker(){\n    PullDocker\n    CheckContainerID\n    StopDocker\n}\n\nwhile getopts \":ht:pru\" option; do\n    case \$option in\n        h) # Display Help\n            Help\n            exit;;\n        t) # Option with argument\n            dockerTag=\"\$OPTARG\"\n            ;;\n        p) # PullDocker\n            PullDocker\n            ;;\n        u) #UpdateDocker\n            UpdateDocker\n            bDockerrun=1\n            ;;\n        r) #RunDocker\n            bDockerrun=1\n            ;;\n        \\?) # Invalid option\n            echo \"Error: Invalid option\"\n            exit;;\n    esac\n\ndone\n\nif [ \$bDockerrun = 1 ]; then\n    echo \"Running docker monsterseppe/iot:\$dockerTag\"\n    docker run -d --privileged --device=/dev/spidev0.0:/dev/spidev0.0 monsterseppe/iot:\$dockerTag\nfi\n" > /usr/local/bin/dockerscript.sh && chmod +x /usr/local/bin/dockerscript.sh'
```
Alternatively
```cmd
sudo touch /usr/local/bin/dockerscript.sh
sudo nano /usr/local/bin/dockerscript.sh
```
### Copy and past this into dockerscript.sh

[dockerscript](../App/DockerScript.sh)


## Creating a `systemd` service
```cmd
sudo bash -c 'echo -e "[Unit]\nDescription=Script to pull docker IOT\nAfter=network-online.target\nWants=network-online.target\n\n[Service]\nExecStart=/usr/local/bin/dockerscript.sh -u -t latest\n\n[Install]\nWantedBy=default.target\n" > /etc/systemd/system/docker-update.service'
```
Alternatively
```cmd
sudo touch /etc/systemd/system/docker-update.service
sudo nano /etc/systemd/system/docker-update.service
```
### Copy and past this into docker-update.service
```Bash
[Unit]
Description=Script to pull docker IOT
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/usr/local/bin/dockerscript.sh -u -t latest

[Install]
WantedBy=default.target
```

## Creating a `systemd` timer
```cmd
sudo bash -c 'echo -e "[Unit]\nDescription=Run docker-update.service 2min after boot and 15 minutes\n\n[Timer]\nOnBootSec=2min\nOnCalendar=*:0/15\nPersistent=true\n\n[Install]\nWantedBy=timers.target\n" > /etc/systemd/system/docker-update.timer'
```
Alternatively
```cmd
sudo touch /etc/systemd/system/docker-update.timer
sudo nano /etc/systemd/system/docker-update.timer
```
### Copy and paste this into docker-update.timer
```Bash
[Unit]
Description=Run docker-update.service 2min after boot and 15 minutes

[Timer]
OnBootSec=2min
OnCalendar=*:0/15
Persistent=true

[Install]
WantedBy=timers.target
```

## Enabling timer
```cmd
sudo systemctl daemon-reload
sudo systemctl enable docker-update.timer
sudo systemctl start docker-update.timer
```
