The slave contains the power control and temperature monitoring components, it doesn't have a user interface.

WARNING: Electric is Dangerous


A key goal design decision is to have two distinct power zones:
 - Power Zone A allows powering of a HLT element, Boiler element, fridge and heater for fermentation
 - Power Zone B allows powering of a 2nd HLT element 2nd Boiler element, pump and extractor fan - this zone is only used during a brewday.

WARNING: Electric is Dangerous - when building the hardware making note of the maximum current support is important, cheaper components may not be rated as high. Be careful not to draw more than the lowest common denominator supports.

# Parts List

* Raspberry Pi B (B+ or Pi2 B)
* 4x 30A Relays [Maplin](http://www.maplin.co.uk/p/30a-spdt-power-relay-240vac-n24aw)
* 2x 30A SSR (DC control)
* 4x Relay Sockets
* 8-channel 5v Relay board [Raspimart](https://www.google.co.uk/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0CCEQFjAA&url=http%3A%2F%2Fraspimart.co.uk%2Fshop%2F5v-dc-eight-8-channel-relay-module-for-arduino-raspberry-pi-pic-avr%2F&ei=JLpwVdvKGcKqUaeEg-gG&usg=AFQjCNHW1pa9KbfURyu6t01GUOMQIrSC4w&sig2=hD_KvhfhWHhreiI5B2ztQQ)
* 2-channel 5v Relay board [Raspimart](http://raspimart.co.uk/shop/5v-dc-two-2-channel-relay-module-for-arduino-raspberry-pi-pic-avr/)
* DS18B20 Temperature Probe (Waterproof) [Raspimart](http://raspimart.co.uk/shop/ds18b20-waterproof-digital-probe-temperature-sensor-thermometer-thermal-module/)
* 4k7 Resistor
* Jumper cables [Raspimart](http://raspimart.co.uk/shop/40pcs-dupont-female-to-female-jumper-wire-ribbon-cable-pi-pic-breadboard-arduino/)
* 2x Power-In Sockets [Farnell](http://uk.farnell.com/neutrik/nac3mpa-1/socket-a-type-chassis-blue/dp/892373?MER=baynote-892373-pr)
* 2x Power-In Plugs [Farnell](http://uk.farnell.com/neutrik/nac3fca/plug-type-a-blue-free/dp/892350?MER=baynote-892350-pr)
* 8x Power-Out Sockets [Farnell](http://uk.farnell.com/neutrik/nac3mpb-1/socket-b-type-chassis-grey/dp/892385?MER=baynote-892385-pr)
* 8x Power-Out Plugs [Farnell](http://uk.farnell.com/neutrik/nac3fcb/plug-type-b-grey-blue-free/dp/892361?MER=baynote-892361-pr)
* 4x XLR Sockets [Farnell](http://uk.farnell.com/neutrik/nc3md-lx-b/plug-xlr-black-3pole/dp/1390133?MER=baynote-1390133-pr)
* 4x XLR Plugs [Farnell](http://uk.farnell.com/rean/rt3fc-b/socket-tiny-xlr-cable-3way/dp/1813715?MER=baynote-1813715-pr)