1. Sudiegiam **Docker**:
```bash
pi@raspberrypi:~ $ curl -fsSL get.docker.com -o get-docker.sh && sh get-docker.sh
```
2. Įtraukiam vartotoją į **docker** grupę, kad **Docker** komandos veiktų su šiuo (pi) vartotoju:
```bash
pi@raspberrypi:~ $ sudo gpasswd -a $USER docker
```
3. Padarom **logout** ir **login** arba paleidžiam komandą, kad pakeitimai įsigaliotų:
```bash
pi@raspberrypi:~ $ sudo newgrp docker
```
4. Sustabdom **docker** ir **containerd** servisus:
```bash
pi@raspberrypi:~ $ sudo systemctl stop docker
pi@raspberrypi:~ $ sudo systemctl stop containerd
```
5. Sukuriam **/mnt/pihdd/containerd/root** ir **/mnt/pihdd/containerd/state** katalogus:
```bash
pi@raspberrypi:~ $ sudo mkdir -p /mnt/pihdd/containerd/root
pi@raspberrypi:~ $ sudo mkdir -p /mnt/pihdd/containerd/state
```
6. Sukonfigūruojam **containerd**, kad duomenys būtų išoriniam diske:
```bash
pi@raspberrypi:~ $ sudo nano /etc/containerd/config.toml
```
ir pakeičiam **root** ir **state** reikšmes atitinkamai į **/mnt/pihdd/containerd/root** ir **/mnt/pihdd/containerd/state**

7. Sukuriam katalogą docker'iui ir perkeliam failus
```bash
pi@raspberrypi:~ $ sudo mkdir /mnt/pihdd/docker
pi@raspberrypi:~ $ sudo rsync -aqxP /var/lib/docker/ /mnt/pihdd/docker
```
8. Sukonfigūruojam servisą:
```bash
pi@raspberrypi:~ $ sudo nano /lib/systemd/system/docker.service
```
ir pakeiciam eilutę  
**ExecStart=/usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock**  
į  
**ExecStart=/usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock -g /mnt/pihdd/docker**

9. Startuojam **docker** servisą (kartu startuoja ir **containerd** servisas):
```bash
pi@raspberrypi:~ $ sudo systemctl daemon-reload
pi@raspberrypi:~ $ sudo systemctl start docker
```
10. Patikrinam ar veikia **docker** servisas:
```bash
pi@raspberrypi:~ $ sudo systemctl is-active docker
```

Links:
* https://medium.freecodecamp.org/the-easy-way-to-set-up-docker-on-a-raspberry-pi-7d24ced073ef
* https://linuxconfig.org/how-to-move-docker-s-default-var-lib-docker-to-another-directory-on-ubuntu-debian-linux