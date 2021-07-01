### Part I: pilot run (kick off)
```
---------
esp32+lora rf module

esp32: only for prototype
--with micropython
--with lua

pros:
--fast prototyping
--easy coding 

cons:
--battery consumption 
--stable (due mcus issue)

suggestion: 
--(1) use other pure mcu as a replacement
--(2) using lora module dev (w/o extra mcu)
```

---
### Part II: production (keep moving in current way)
```
--------------------------------
(*preferred*) 
rak7431 lora class c with modbus 

key: 12v -24v voltage for modbus

modbus
cons: 
--industrial std 
--commodity available
--command driving
--std format of data
--support read and write
```

---
### Part III: how it look like
>https://www.rakwireless.com/en-us/wis-gate
>>https://www.rakwireless.com/en-us/wis-node
>>>
fig31:<br>
![](https://circuitdigest.com/sites/default/files/projectimage_mic/Interfacing-ESP32-SX1278-LoRa-Module-with-ESP32.jpg)<br>

fig32:<br>
![](https://www.rakwireless.com/resources/products/lora-boards-and-nodes/rak7431-lorawan-bridge/topology.png?w=500&dpr=2&s=6994fb0e15eb7343bd9458cf8f9254ca)<br>

---
### why rak 
>https://www.rakwireless.com/en-us/company/wisblock-series
>>https://www.rakwireless.com/en-us/wis-link
>>>https://store.rakwireless.com/collections/accessories
```
first, follow rak h/w components:
(complete product line and standard size)

then, replace some parts one by one and step by step
```

fig33:<br>
![](https://www.rakwireless.com/resources/misc/ops/wisblock/main-image.png?s=94213c49397019e64628d9bcbe0f924e)<br>

fig34:<br>
![]()

