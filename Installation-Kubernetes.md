OpenCCU kann auf Kubernetes-Knoten mit **amd64 (x86_64)**- oder **arm64 (aarch64)**-Architektur betrieben werden. So lässt sich OpenCCU zusammen mit anderen Hausautomations-Komponenten betreiben und Kubernetes-Funktionen wie Hochverfügbarkeit nutzen. Die Bereitstellung erfolgt über den Helm-Chart **`openccu`**.

---

## Voraussetzungen

* Ein Debian-basiertes **amd64**- oder **arm64**-Host-System (32-Bit-Systeme werden seit OpenCCU 3.87.6.20260313 nicht mehr unterstützt).
* Ein [unterstütztes Funkmodul](Einleitung#voraussetzungen) am Kubernetes-Knoten, auf dem OpenCCU laufen soll.

### Host für Kubernetes vorbereiten (MicroK8s)

> **Hinweis:** Für andere Plattformen gibt es offizielle **[MicroK8s-Tutorials](https://microk8s.io/tutorials)**. Diese wurden **nicht** mit OpenCCU getestet. Erfahrungsberichte und Ergänzungen in diesem Wiki sind willkommen.

1. Sicherstellen, dass **snapd** installiert ist:
   ```sh
   sudo apt install snapd
   ```
2. **MicroK8s** installieren:
   ```sh
   sudo snap install microk8s --classic
   ```
3. Basis-Add-ons aktivieren:
   ```sh
   sudo microk8s enable dns helm storage
   ```
4. Bereitschaft prüfen:
   ```sh
   sudo microk8s status
   ```

### Host für Homematic/Homematic IP-Geräte vorbereiten

1. **piVCCU-Kernel-Module** installieren (erforderlich für Funkmodule wie `RPI-RF-MOD`, `HM-MOD-RPI-PCB`, `HmIP-RFUSB` sowie die Adapter `HB-RF-USB(-2)`/`HB-RF-ETH`; mindestens Version **1.0.88**):
   ```sh
   wget -qO - https://apt.pivccu.de/piVCCU/public.key | sudo gpg --dearmor -o /usr/share/keyrings/pivccu-archive-keyring.gpg
   sudo sh -c 'echo "deb [signed-by=/usr/share/keyrings/pivccu-archive-keyring.gpg] https://apt.pivccu.de/piVCCU stable main" >/etc/apt/sources.list.d/pivccu.list'
   sudo apt update
   sudo apt install build-essential bison flex libssl-dev
   sudo apt install pivccu-modules-dkms
   ```
   Für das Übersetzen der Module werden die **Kernel-Header** des laufenden Kernels benötigt (z. B. `linux-headers-rpi-v8` unter Raspberry Pi OS bzw. `linux-headers-$(uname -r)` unter Debian/Ubuntu).
2. Sicherstellen, dass das Modul **`eq3_char_loop`** beim Systemstart geladen wird:
   ```sh
   echo eq3_char_loop | sudo tee /etc/modules-load.d/eq3_char_loop.conf
   ```
3. Die Kernel-Module jetzt starten/laden:
   ```sh
   sudo service pivccu-dkms start
   sudo modprobe eq3_char_loop
   ```
4. Für GPIO-Funkmodule und `HmIP-RFUSB` sind ggf. dieselben zusätzlichen Schritte (Device-Tree-Overlays, udev-Regeln) wie bei der [Docker-Installation](Installation-Docker-OCI#abhängigkeiten-auf-dem-host) erforderlich.

---

## Installation des OpenCCU Helm-Charts

1. Das OpenCCU-Helm-Repository hinzufügen:
   ```sh
   sudo microk8s helm repo add openccu https://openccu.github.io/OpenCCU
   ```

2. OpenCCU installieren

   Der Chart basiert auf der **[bjw-s common library](https://bjw-s-labs.github.io/helm-charts/docs/common-library/)**. Über deren Persistenz-Einstellungen (siehe **[Storage-Dokumentation](https://bjw-s-labs.github.io/helm-charts/docs/common-library/)**) wird festgelegt, wo die **OpenCCU-Daten** gespeichert werden. Ohne aktivierte Persistenz gehen die Daten bei einem Neustart **verloren** (nur für Testzwecke geeignet).

   Mit einem PersistentVolumeClaim (PVC):
   ```sh
   sudo microk8s helm install openccu openccu/openccu \
        --set persistence.data.enabled=true
   ```

   Oder mit einem **hostPath** auf dem Knoten:
   ```sh
   sudo microk8s helm install openccu openccu/openccu \
        --set persistence.data.enabled=true \
        --set persistence.data.type=hostPath \
        --set persistence.data.hostPath=<persistentes Datenverzeichnis>
   ```

3. Bei erfolgreicher Bereitstellung gibt Helm **NOTES** mit Hinweisen zum Zugriff auf die **WebUI** aus. Anschließend helfen die [ersten Schritte nach der Installation](Installation#erste-schritte-nach-der-installation) bei der weiteren Einrichtung.

4. Weitere Optionen sind beim Chart auf **Artifact Hub** beschrieben:
   <https://artifacthub.io/packages/helm/openccu/openccu>

## Updates

Updates erfolgen über Helm:
```sh
sudo microk8s helm repo update
sudo microk8s helm upgrade openccu openccu/openccu --reuse-values
```

## Deinstallation

```sh
sudo microk8s helm uninstall openccu
```
Ein angelegter PersistentVolumeClaim bzw. das hostPath-Verzeichnis mit den OpenCCU-Daten bleibt dabei erhalten und muss bei Bedarf manuell entfernt werden.
