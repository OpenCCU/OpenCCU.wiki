<img src="images/ova/qemu/qemu-schritt0.png" width="250px" align="right">

Wenn du **QEMU/KVM** unter Linux als Virtualisierungsumgebung verwenden möchtest, kannst du mit den folgenden Schritten ein virtuelles **OpenCCU**-System grundlegend installieren und starten.

## Schritt-für-Schritt

1. **Download**  
   Für QEMU/KVM sollte die **`*.ova`** verwendet werden. Lade sie unter **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)** herunter.  
   *Hinweis:* Die **`*.zip`** wird **nur** für **spätere WebUI-Updates** der bereits installierten VM benötigt. Für die **Erstinstallation** reicht die **`*.ova`**.

2. **OVA entpacken**  
   QEMU/KVM kann eine OVA nicht in einem Schritt importieren. Entpacke die Datei daher zunächst:
   ```sh
   mkdir OpenCCU
   cd OpenCCU
   tar xvf ../OpenCCU-X.XX.XX.XXXXXXXX.ova
   ```

3. **VMDK → QCOW2 konvertieren**  
   Die in der OVA enthaltene **`*.vmdk`** ist in QEMU unpraktisch. Wandle sie in **`*.qcow2`** um:
   ```sh
   qemu-img convert -O qcow2 OpenCCU.vmdk OpenCCU.qcow2
   ```

4. **QCOW2 vergrößern**  
   Damit die Nutzerpartition (`/usr/local`) ausreichend Platz hat, vergrößere die **`*.qcow2`** z. B. um **5 GB** (Minimum **3 GB**):
   ```sh
   qemu-img resize OpenCCU.qcow2 +5G
   ```

5. **Erster Start**  
   Starte OpenCCU mit QEMU/KVM, z. B. so:
   ```sh
   qemu-system-x86_64 -vnc :1 -m 2048 --enable-kvm \
                      -drive file=OpenCCU.qcow2,if=virtio \
                      -netdev user,id=network0 -net nic,model=virtio,macaddr=00:00:00:00:00:01 -net tap,ifname=tap0 \
                      -chardev socket,path=/tmp/qga.sock,server=on,wait=off,id=qga0 \
                      -device virtio-serial -device virtserialport,chardev=qga0,name=org.qemu.guest_agent.0
   ```
   Anschließend kannst du dich per **VNC** verbinden, z. B.:
   ```sh
   vncviewer :1
   ```
   Die VM-Konsole sollte sichtbar sein und den Boot-Vorgang anzeigen.

6. **USB-Funkmodul durchreichen (optional)**  
   Soll ein am Host angeschlossenes **`HB-RF-USB`** an die VM weitergereicht werden, ergänze die Startzeile um:
   ```sh
   -usb -device usb-host,vendorid=0x0403,productid=0x6f70
   ```
