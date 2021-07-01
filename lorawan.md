---
### part I: general speaking (what)
```
rules:
--security empowered
--commodity availability
--lightweight

db: (key-value non-SQL [no RDB SQL])
--mongodb (current) 
--redis
(keep simple)

data exchange:
--json
--text
--cvs

server base
>general term
--distribution
--client-server
--clusting
--parallel/concurrent

>professional addressing
--failover tolerance (analog h/w watchdog) 
--deadlock preventing (no-share memory)
--scalibiltiy (mutli-nodes operation)
--reliablity (almost non-stop except h/w failure)
```

---
### Part II: major iot protocol review (why)
> https://www.programmersought.com/article/67116349935/#2、MQTT-SN协议
```
1. MQTT protocol
2. MQTT-SN protocol
3. CoAP protocol
4. LwM2M protocol
5. HTTP protocol
(layer 3 [ip])

6. LoRaWAN protocol
7. NB-IoT protocol
(layer 2 [hal Hardware Abstraction Layer])(KISS)

```

---
### Part III: new research paper (how)
> Service_Oriented_Architecture_for_Interconnecting_LoRa_Devices_with_the_Cloud
>>https://www.researchgate.net/publication/331789948_Service_Oriented_Architecture_for_Interconnecting_LoRa_Devices_with_the_Cloud

recomment
```lua
--femto gw 
--distance 700m
```

---
fig11: <br>
![](https://www.researchgate.net/profile/Euripides-Petrakis/publication/331789948/figure/fig1/AS:862596806754304@1582670513291/LoRaWare-ecosystem.ppm)

fig12: <br>
![](https://www.researchgate.net/profile/Euripides-Petrakis/publication/331789948/figure/fig2/AS:862596806746112@1582670513381/LoRa-gateway.ppm)

fig13: <br>
![](https://www.researchgate.net/profile/Euripides-Petrakis/publication/331789948/figure/fig3/AS:862596806762496@1582670513431/Network-server-MQTT-Broker-It-subscribes-to-payload-published-on-LoRa-gateway-bridge-In.ppm)

fig14: <br>
![](https://www.researchgate.net/profile/Euripides-Petrakis/publication/331789948/figure/fig4/AS:862596806737922@1582670513473/Connecting-IoT-devices-to-FIWARE.ppm)

fig15: <br>
![](https://www.researchgate.net/profile/Euripides-Petrakis/publication/331789948/figure/tbl1/AS:862596810944513@1582670514370/Response-time-for-each-service.png)

