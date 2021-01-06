*Work In Progress* - This is not an official platform yet!

# Docker on Debian-based Linux

## Quick start

1. Ensure you install docker
   - Ubuntu: `sudo snap install docker`
2. Download the `deploy_RaspberryMatic_container.sh` from the releases page.
   - you need to ensure it has execution rights: `chmod 755 deploy_RaspberryMatic_container.sh`
3. Execute the script: `sudo ./deploy_RaspberryMatic_container.sh`
   - the script will install the (pivccu-modules-dkms)[https://github.com/alexreinert/piVCCU] the first time
   - the container will start the container in daemon mode with the default settings

# Docker on WSL
TBD - It should be able to follow the above instructions