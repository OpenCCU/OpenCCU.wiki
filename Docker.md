# WIP

*Work In Progress* - This is not an official platform yet!

See [issue](https://github.com/jens-maus/RaspberryMatic/issues/786)

Your test is welcomed to ensure is stable for an official release. Until then the official docker images are available please install with: `CCU_OCI_REPO="ghcr.io/angelnu/raspberrymatic" CCU_OCI_TAG="snapshot-oci" ./buildroot-external/board/oci/deploy.sh`. You can the deploy.sh from [here](https://github.com/jens-maus/RaspberryMatic/blob/689505060a7f565c1cd839d25393270f4a4fcff6/buildroot-external/board/oci/deploy.sh)

# Docker on Debian-based Linux

## Quick start

1. Ensure you install docker
   - Ubuntu: `sudo snap install docker`
2. Download the `RaspberryMatic-<version>-deploy-container.sh` from the releases page.
   - you need to ensure it has execution rights: `chmod 755 RaspberryMatic-<version>-deploy-container.sh`
3. Execute the script: `sudo ./RaspberryMatic-<version>-deploy-container.sh`
   - the script will install the (pivccu-modules-dkms)[https://github.com/alexreinert/piVCCU] the first time
   - the container will start the container in daemon mode with the default settings

## Migrating from angelnu/ccu
If you come from (angelnu docker CCU)[https://github.com/angelnu/docker-ccu] you can update following the same install instructions as above. Your data will be preserved.
- if you changed the default data volume or container name please see the additional settings bellow to adjust.

## Update
- from Host (recommended `docker way`) - same instructions as the original deploy - it will refresh the image according to the selected tag and re-create the container
- from the Web UI - follow the regular RaspberryMatic update instructions

## Additional deploy settings

You can pass variables to change the defaults in the script:
- CCU_REGA_HTTPS_PORT
  - HTTPS port -> mapped to port 443 in container
  - Default: 8443
- CCU_REGA_HTTP_PORT
  - HTTP port -> mapped to port 80 in container
  - Default: 8080
- CCU_SSH_PORT
  - SSH port -> mapped to port 22 in container
  - Default: 2222
- CCU_PORTS_TO_OPEN
  - Additional ports to open
  - Default: "2001 2010"
- CCU_DATA_VOLUMEN
  - Name of the docker volume where CCU data will persist. It can be a local location as well such as a mounted NAS folder, cluster fs (glusterfs), etc.
  - Default: "ccu_data"
- CCU_OCI_REPO
  - Container repository to use
  - Default: "ghcr.io/jens-maus/raspberrymatic"
- CCU_OCI_TAG
  - Container image tag to use
  - Default: "latest"
- CCU_OCI_TAG
  - Name of the container instance (by default use same as (angelnu/ccu)[https://github.com/angelnu/docker-ccu] for easier migration)
  - Default: "ccu"
- CCU_DOCKER_OPTIONS
  - Additional options for docker run
  - Default: ""

# Docker on WSL
TBD - It should be able to follow the above instructions