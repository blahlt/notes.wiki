1. Sukuriam Dockerfile failą:
```bash
pi@raspberrypi:~ $ sudo mkdir -p /mnt/pihdd/rabbitmq && cd /mnt/pihdd/rabbitmq
pi@raspberrypi:/mnt/pihdd/rabbitmq $ sudo nano Dockerfile
```
2. Dockerfile irašom:
```dockerfile
FROM arm32v7/rabbitmq:management
RUN rabbitmq-plugins enable --offline rabbitmq_mqtt rabbitmq_management
```
2. Sukuriam **Docker image** su **mqttandmng** tag'u ir **rabbitmq_mqtt** (plugin'as, kad veiktų mqtt su 1883 portu) ir **management** plugins'ais (https://www.rabbitmq.com/mqtt.html#enabling-plugin, https://hub.docker.com/r/arm32v7/rabbitmq/#enabling-plugins):
```bash
pi@raspberrypi:/mnt/pihdd/rabbitmq $ docker build -t arm32v7/rabbitmq:mqttandmng .
```

**[!!! TODO !!!] Reikia iškelti konfiguraciją ir duomenis į docker volume**

3. Paleidziam **Docker** konteinerį:
```bash
pi@raspberrypi:~ $ docker run -d --hostname my-rabbit --name some-rabbit --restart=unless-stopped --net=host arm32v7/rabbitmq:mqttandmng
```
4. Atsidarome **RabbitMQ Management** puslapį (pvz.: http://192.168.0.106:15672), pridedam naują vartotoją (pvz.: ruser:rpass) ir padarom "Set permission"