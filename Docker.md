**Work In Progress** - This is not an official platform yet. Any information here is subject to change!

See [issue](https://github.com/jens-maus/RaspberryMatic/issues/786) for reporting your experience with the new docker platform.

Your test is welcomed to ensure is stable for an official release.

**DEPENDENCY NOTICE**

Please note, that for using a homematic RF module like the RPI-RF-MOD or HM-MOD-RPI-PCB the installation of dedicated kernel modules on the host system is required. This can be either performed using a distributed `deploy.sh` installation script or manually. In either cases, kernel modules are installed that are kindly developed and distributed by the author of the [piVCCU](https://github.com/alexreinert/piVCCU) (@alexreinert). In addition, please note that the current version of the `deploy.sh` directly applies changes to the host system where the docker container is started, thus care should be taken when executing it via `sudo`/root rights.

## Debian/Ubuntu-based Linux

### Quick start (using deploy script)

1. Ensure you installed docker:
   - `sudo apt install docker`
2. Download `deploy.sh`:
   ```
   wget https://raw.githubusercontent.com/jens-maus/RaspberryMatic/master/buildroot-external/board/oci/deploy.sh
   chmod 755 deploy.sh
   ```
3. Execute the script:
   - `sudo CCU_OCI_TAG="snapshot" ./deploy.sh`
   - the script will install all dependencies (including [pivccu-modules-dkms](https://github.com/alexreinert/piVCCU)) on first run.
   - the container will start the container in daemon mode with default settings

### Quick start (manual installation)

1. Ensure you installed docker:
   - `sudo apt install docker`
2. Pull docker image:
   - `docker pull ghcr.io/jens-maus/raspberrymatic:snapshot`
3. Install [pivccu-modules-dkms](https://github.com/alexreinert/piVCCU) kernel modules (required for RPI-RF-MOD/HM-MOD-RPI-PCB use):
   ```
   wget -q -O - https://www.pivccu.de/piVCCU/public.key | sudo apt-key add -
   sudo bash -c 'echo "deb https://www.pivccu.de/piVCCU stable main" > /etc/apt/sources.list.d/pivccu.list'
   sudo apt update
   sudo apt install build-essential bison flex libssl-dev
   sudo apt install pivccu-modules-dkms
   sudo service pivccu-dkms start
   ```
4. Install/Load `eq3loop` kernel module:
   ```
   echo eq3_char_loop >/etc/modules-load.d/eq3_char_loop.conf
   modprobe eq3_char_loop
   ```
5. Run the raspberrymatic docker using cmd-line:
   ```
   docker run --tty --interactive --name ccu --volume=ccu_data:/usr/local --publish=8080:80 --privileged --restart=always --stop-timeout=30 --hostname homematic-raspi ghcr.io/jens-maus/raspberrymatic:snapshot
   ```

### Quick start (using docker compose)

1. Ensure you installed docker:
   - `sudo apt install docker`
2. Add the following to your `docker-compose.yml`:
   ```yaml
   services:
     raspberrymatic:
       image: ghcr.io/jens-maus/raspberrymatic:snapshot
       container_name: ccu
       hostname: homematic-raspi
       privileged: true
       volumes:
         - ccu_data:/usr/local
       ports:
         - "8080:80"
         - "2001:2001"
         - "2010:2010"
         - "9292:9292"
         - "8181:8181"
       restart: unless-stopped
       stop_grace_period: 30s
   ```
3. Install the [pivccu-modules-dkms](https://github.com/alexreinert/piVCCU) kernel modules and load the `eq3loop` kernel module as documented in the manual installation step above
4. Start your docker compose environment:
   - `docker-compose up -d`

#### Migration from angelnu/ccu
If you come from [angelnu docker CCU](https://github.com/angelnu/docker-ccu) you can update following the same install instructions as above. Your data will be preserved. If you previously changed the default data volume or container name please see the additional settings below to adjust.

#### Update
- from Host (the recommended "docker way") - same instructions as the original deploy - it will refresh the image according to the selected tag and re-create the container
- from the Web UI - follow the regular RaspberryMatic update instructions

### Additional deploy settings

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
  - Default: "2001 2010 8181"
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
- `CCU_DOCKER_STOP_TIMEOUT`
  - time allowed to stop the container before Docker kills it
  - Default: 30 (seconds)

## Docker on WSL
TBD - It should be able to follow the above instructions