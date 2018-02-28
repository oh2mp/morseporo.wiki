# Morseporo
A simple WLAN-configurable morse blinker for ESP8266

**CAUTION! Don't control mains voltage with this unless you *really* know what you are doing!**

Morseporo is Finnish for morse reindeer. The name is because this was originally made for blinking a LED reindeer.

## Background

It has been a tradition that people bring many kinds of different electric
gizmos to amateur radio summer camp. Several years ago I got an idea that
a LED reindeer would be cool because those are so tasteless and ugly, and
that kind of christmas item would cause fun in july. Luckily one of my
friends was working at electronics recycling point, and someone brought
such reindeer there. So I got it!

It was clear from the beginning that the reindeer must blink some 
message on morse code. The first version was made with a Raspberry Pi 
that I already had and the blinker was done with a short Perl script.
Later I needed that RasPi elsewhere and decided to build the new 
controller with ESP8266. And yes, a RasPi is a huge overkill for this kind
of a simple job.

See information for [Hardware](Hardware) and [Software](Software).

[![Morseporo](img/morsepoross1.png)](https://www.youtube.com/watch?v=tmzrrxh1zJA)

