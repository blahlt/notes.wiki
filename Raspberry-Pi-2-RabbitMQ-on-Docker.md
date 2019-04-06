1. Sukuriam kataloga **RabbitMQ** konfigūracijos failams:
```bash
pi@raspberrypi:~ $ sudo mkdir -p /mnt/pihdd/rabbitmq/config && sudo chmod a+w /mnt/pihdd/rabbitmq/config && sudo mkdir -p /mnt/pihdd/rabbitmq/data && sudo chmod a+w /mnt/pihdd/rabbitmq/data
```

2. Sukuriam **Dockerfile** failą, kuriame pridedam **rabbitmq_mqtt** (plugin'as, kad veiktu mqtt su 1883 portu) ir **management** plugin'us (https://www.rabbitmq.com/mqtt.html#enabling-plugin, https://hub.docker.com/r/arm32v7/rabbitmq/#enabling-plugins):
```bash
pi@raspberrypi:~ $ sudo nano /mnt/pihdd/rabbitmq/Dockerfile
```
ir irasom
```dockerfile
FROM arm32v7/rabbitmq:management
RUN rabbitmq-plugins enable --offline rabbitmq_mqtt rabbitmq_management
```

3. Sukuriam **Docker** image su **mqttandmng** tag'u:
```bash
pi@raspberrypi:~ $ cd /mnt/pihdd/rabbitmq && docker build -t arm32v7/rabbitmq:mqttandmng .
```

4. Sukuriam konfigūracijas:
```bash
pi@raspberrypi:/mnt/pihdd/rabbitmq $ sudo nano /mnt/pihdd/rabbitmq/config/rabbitmq.conf
```
irašom:
```
loopback_users.guest = false
listeners.tcp.default = 5672
hipe_compile = false
management.listener.port = 15672
management.listener.ssl = false
```
ir
```bash
pi@raspberrypi:/mnt/pihdd/rabbitmq $ sudo nano /mnt/pihdd/rabbitmq/config/enabled_plugins
```
irašom
```
[rabbitmq_management,rabbitmq_mqtt].
```

5. Paleidziam **Docker** konteinerį:
```bash
pi@raspberrypi:/mnt/pihdd/rabbitmq $ docker run -d --hostname my-rabbit --name some-rabbit -v /mnt/pihdd/rabbitmq/config:/etc/rabbitmq -v /mnt/pihdd/rabbitmq/data:/var/lib/rabbitmq --restart=unless-stopped --net=host arm32v7/rabbitmq:mqttandmng
```

6. Atsidarome **RabbitMQ** management puslapį (pvz.: http://192.168.0.106:15672), pridedam naują vartotoją (pvz.: ruser:rpass) ir padarom "Set permission"
