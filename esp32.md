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
``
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