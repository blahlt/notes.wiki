1. Paleidžiam **Home Assistant** konteinerį:
```bash
pi@raspberrypi:~ $ docker run --init -d --name="home-assistant" -v /mnt/pihdd/homeassistant:/config -v /etc/localtime:/etc/localtime:ro --restart=unless-stopped --net=host homeassistant/raspberrypi2-homeassistant
```
2. Patikrinam ar startavo ir koks **Home Assistant** adresas:
```
pi@raspberrypi:~ $ docker logs 5ac3545fa729
```
3. Naršyklėje atidarome Home Assistant (pvz. http://192.168.0.106:8123) ir sukuriam vartotoją, pvz hauser:hapass (pirma kartą kažkodėl nulūžo ssh prisijungimas)

* https://www.home-assistant.io/docs/installation/docker/