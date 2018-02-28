# Hardware

ESP8266 project board a.k.a. NodeMCU is available eg. [here](https://www.banggood.com/Geekcreit-Doit-NodeMcu-Lua-ESP8266-ESP-12E-WIFI-Development-Board-p-985891.html?p=6H24052869562201510Z)
and sold for $3.79 when writing this.

Two channel solid state relay module is available eg. [here](https://www.banggood.com/Two-way-Solid-State-Relay-Module-For-Arduino-p-979855.html?p=6H24052869562201510Z)
and sold for $4.61 when writing this. 

I took just a random 12V power and used a step down DC-DC converter to drop the voltage to 5V DC.
The relay module wants 5V and NodeMCU accepts anything from 3.3V to 20V so they can both be powered
via this. I used [this](https://www.banggood.com/DC-DC-Boost-Buck-Adjustable-Step-Up-Step-Down-Automatic-Converter-XL6009-Module-p-1087346.html?p=6H24052869562201510Z)
cheap step down converter that costs $2.63 when writing this.

Just connect the 5V DC to relay module DC+ and DC- and Vin & GND to NodeMCU. Connect Data pins D1 and D2
to the signal inputs of the relay module and then you're done.

![modules](img/morseporo_modules.jpg)

