1. Sudiegiam **Docker**:
```bash
pi@raspberrypi:~ $ curl -fsSL get.docker.com -o get-docker.sh && sh get-docker.sh
```
Jei rodo klaidą "curl: (60) SSL certificate problem: certificate is not yet valid" tai:
```
pi@raspberrypi:~ $ wget --no-check-certificate https://curl.haxx.se/ca/cacert.pem
pi@raspberrypi:~ $ mv cacert.pem cacert.crt
pi@raspberrypi:~ $ sudo mv cacert.crt /usr/local/share/ca-certificates/
pi@raspberrypi:~ $ sudo update-ca-certificates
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

7. Startuojam **docker** servisą (kartu startuoja ir **containerd** servisas):
```bash
pi@raspberrypi:~ $ sudo sudo systemctl start docker
```
8. Patikrinam ar veikia **docker** servisas:
```bash
pi@raspberrypi:~ $ sudo systemctl is-active docker
```

Links:
* https://medium.freecodecamp.org/the-easy-way-to-set-up-docker-on-a-raspberry-pi-7d24ced073ef
* https://linuxconfig.org/how-to-move-docker-s-default-var-lib-docker-to-another-directory-on-ubuntu-debian-linux