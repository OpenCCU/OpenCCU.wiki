<img src="images/ova/qemu/qemu-schritt0.png" width="250px" align="right">

Wenn man als Virtualisierungsumgebung direkt QEmu unter einem Linux System nutzen möchte um ein virtuelles RaspberryMatic System zu betrieben, so kann man mit der folgenden Schritt-für-Schritt Anleitung eine Grundinstallation eines virtuellen RaspberryMatic Systems unter QEmu vornehmen:

1. **Download:** Bei Nutzung von "QEmu KVM" sollte man die `*.ova` Datei zur Installation nutzen. Diese kann man von [Releases](https://github.com/jens-maus/RaspberryMatic/releases/latest) direkt als `*.ova` Datei herunterladen. Bitte hierbei beachten, das die `*.zip` Datei nur für spätere WebUI-basierte Updates der virtuellen Maschine benötigt wird. D.h. für die Grundinstallation braucht man lediglich einmalig die `*.ova` Datei.
2. **.ova Datei entpacken:** In QEmu KVM kann die *.ova nicht direkt mit einem Schritt importiert werden. Deshalb muss erst einmal die `*.ova` Datei wie folgt entpackt werden:
   ```sh
   mkdir RaspberryMatic
   cd RaspberryMatic
   tar xvf ../RaspberryMatic-X.XX.XX.XXXXXXXX.ova
   ```
3. **.vmdk in kompatibles .qcow2 konvertieren:** Da in QEmu nicht direkt `*.vmdk` Dateien genutzt werden können muss mit dem folgenden Befehl erst die `*.vmdk` Datei in eine `*.qcow2` Datei konvertiert werden:
   ```sh
   qemu-img convert -O qcow2 RaspberryMatic.vmdk RaspberryMatic.qcow2
   ```
4. **Vergrößern der .qcow2 Datei:** Damit die Größe der Nutzerpartition (`/usr/local`) innerhalb von RaspberryMatic ausreichend ist kann mit dem folgenden Befehl die `*.qcow2` Datei wie folgt um z.B. 5GB auf ~6GB vergrößert werden (Minimum sollten 3GB sein):
   ```sh
   qemu-img resize RaspberryMatic.qcow2 +5G
   ```
5. Das erste mal starten: Nun kann bereits mit dem folgenden Kommando RaspberryMatic innerhalb von QEmu KVM gestartet werden:
   ```sh
   qemu-system-x86_64 -vnc :1 -m 2048 --enable-kvm \
                    -drive file=RaspberryMatic.qcow2,if=virtio \
                    -netdev user,id=network0 -net nic,model=virtio,macaddr=00:00:00:00:00:01 -net tap,ifname=tap0 \
                    -chardev socket,path=/tmp/qga.sock,server=on,wait=off,id=qga0 \
                    -device virtio-serial -device virtserialport,chardev=qga0,name=org.qemu.guest_agent.0
   ```
   Danach sollte dann die RaspberryMatic VM starten. Wenn man sich dann z.B. mit einem vncviewer auf port :1 via 
   folgendem Kommando verbindet sollte die Konsole wie gewohnt zu sehen sein und man sollte RaspberryMatic beim 
   starten zuschauen können:
   ```sh
   vncviewer :1
   ```
6. **Mit USB Verbindung zu Funkmodul starten:** Möchte man dann der RaspberryMatic nun z.B. ein `HB-RF-USB` zuweisen das an den Host bereits angeschlossen ist so kann man die folgenden zusätzlichen Kommandozeilenparameter zum vorherigen Kommando noch hinzufügen:
   ```sh
   -usb -device usb-host,vendorid=0x0403,productid=0x6f70 
   ```