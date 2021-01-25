# Attention

## Work in Progress
The container version of RaspberryMatic is an experimental feature - see [issue](https://github.com/jens-maus/RaspberryMatic/issues/1090)

## Advanced setup
Running in Kubernetes or its variants (OpenShift, MicroK8S, etc) requires good knowledge of the platform. So you should only try if you know the platforms and you are familiar with deploying your own features there.

For an easier way to deploy as container please deploy in[Docker](Installation-Docker-OCI).

# Introduction

It is possible to deploy the RaspberryMatic in Kubernetes nodes running on x86_64, arm or arm64. This allows to combine with other home automation components and High Availability solutions.

# Requirements
- working K8S cluster in x86, arm or arm64 such as [microk8s](https://microk8s.io/)
- [Helm](https://helm.sh/)

# Steps
1. follow the Host Setup instructions for [Docker/OCI](Installation-Docker-OCI). This is required to access the Homematic Hardware
2. set a label for the nodes where Raspberry will run - the nodes will need to have access to a Homematic module, either locally or remote (gateway or [HB-RF-ETH](https://github.com/alexreinert/PCB/tree/master/HB-RF-ETH) )
3. Add Helm repository: `helm repo add my_test https://jens-maus.github.io/RaspberryMatic/`
4. Create a directory for the RaspberryMatic persistent data (see next step) in the Kubernetes node where Raspberrymatic will run. If your Kubernetes cluster already has a default persistent claim class then you can let hostPath unset.
4. Deploy RaspberryMatic: `helm install --set persistence.hostPath=<persistent data directory> raspberrymatic raspberrymatic/raspberrymatic`
5. If the deployment is successful you will get instructions to connect to the WebUI