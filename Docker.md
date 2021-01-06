# Docker / Container

**Work In Progress** - This is not an official platform yet. Any information here is subject to change!

See [issue](https://github.com/jens-maus/RaspberryMatic/issues/786) for reporting your experience with the new docker platform.

Your test is welcomed to ensure is stable for an official release.

## Debian/Ubuntu-based Linux

### Quick start (using deploy script)

1. Ensure you installed docker:
   - `sudo apt install docker`
2. Download the `RaspberryMatic-<version>-deploy-container.sh` from the releases page.
   - you need to ensure it has execution rights: `chmod 755 RaspberryMatic-<version>-deploy-container.sh`
3. Execute the script: `sudo ./RaspberryMatic-<version>-deploy-container.sh`
   - the script will install the [pivccu-modules-dkms](https://github.com/alexreinert/piVCCU) the first time
   - the container will start the container in daemon mode with default settings

### Quick start (manual installation)

1. Ensure you install docker
   - `sudo apt install docker`
2. Pull docker image:
   - `docker pull ghcr.io/jens-maus/raspberrymatic:snapshot`
3. Run the raspberrymatic docker using cmd-line:
   - `docker run -ti --name ccu -v ccu_data:/usr/local -p 8080:80 --privileged --restart=always --hostname homematic-raspi ghcr.io/jens-maus/raspberrymatic:snapshot`

#### Migration from angelnu/ccu
If you come from [angelnu docker CCU](https://github.com/angelnu/docker-ccu) you can update following the same install instructions as above. Your data will be preserved. If you previously changed the default data volume or container name please see the additional settings below to adjust.

#### Update
- from Host (the recommended "docker way") - same instructions as the original deploy - it will refresh the image according to the selected tag and re-create the container
- from the Web UI - follow the regular RaspberryMatic update instructions

## Additional deploy settings

You can pass variables to change the defaults in the script:
- `CCU_REGA_HTTPS_PORT`
  - HTTPS port -> mapped to port 443 in container
  - Default: 8443
- `CCU_REGA_HTTP_PORT`
  - HTTP port -> mapped to port 80 in container
  - Default: 8080
- `CCU_SSH_PORT`
  - SSH port -> mapped to port 22 in container
  - Default: 2222
- `CCU_PORTS_TO_OPEN`
  - Additional ports to open
  - Default: "2001 2010"
- `CCU_DATA_VOLUMEN`
  - Name of the docker volume where CCU data will persist. It can be a local location as well such as a mounted NAS folder, cluster fs (glusterfs), etc.
  - Default: "ccu_data"
- `CCU_OCI_REPO`
  - Container repository to use
  - Default: "ghcr.io/jens-maus/raspberrymatic"
- `CCU_OCI_TAG`
  - Container image tag to use
  - Default: "latest"
- `CCU_OCI_TAG`
  - Name of the container instance (by default uses same as [angelnu/ccu](https://github.com/angelnu/docker-ccu) for easier migration)
  - Default: "ccu"
- `CCU_DOCKER_OPTIONS`
  - Additional options for docker run
  - Default: ""

## Docker on WSL
TBD - It should be able to follow the above instructions