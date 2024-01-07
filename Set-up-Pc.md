## Setting up SSH
### generating key 
```cmd
ssh-keygen -t ed25519 "your@email.address" 
```
### SSH into Iot 
```cmd
ssh [user]@[Ip of the device]
```
## Tailscale:

In order to setup tailscale you will need a tailscale account and a github account it is important to link these accounts. Then you can go to [Tailscale](https://tailscale.com/download/windows) and download it. Once the installation is complete you will need to add your PC or laptop to the list of devices. This can be done by opening Tailscale and following the steps the installer will give you. Once this is complete the admin console can be accessed, and if you or your team needs to access the Pi remotely. If the Pi is yours this should already have happend with the steps above but for your team members you will need to create an invite to add the device.
> Note also set up tail scale on your IoT Device [insert link]
## Setting up Docker

* Creating a Docker hub account 

* Generating Docker token (this will be used to upload your docker image from github to dockerhub)

## Github

* Cloning this repository 

* Adding github secrets 

## Running the github action