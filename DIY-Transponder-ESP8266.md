# ESP8266

## Part 1
The ESP8266 is a Wi-Fi enabled microprocessor that can be had for under $10 from major online retailors (think, really big company that ships in two days)... Ebay has them for as low as $3 each. specificly "ESP8266 Serial Esp-01 WIFI Wireless Transceiver Module Send Receive LWIP AP+STA"

Anyway, LapTrackerTK isn't much good unless you send data to it somehow. Here be the ESP8266 to the rescue.

Step 1:
 Purchase the ESP8266 from online retailers.

![ESP8266](https://github.com/badbeef67/laptrackertk/blob/master/wikipics/ESP8266.png)

Step 2:
 To program and interact with the ESP8266 you need a USB to Serial adapter. I'm no expert in this department and I wouldn't necessary suggest getting the adapter I did, but it worked anyway after some tinkering... I purchased the CP2102 adapter which came with some header pin cables. Caution: See step 5 before considering this serial adapter! I have no other suggestions on another adapter however...

![CP2102](https://github.com/badbeef67/laptrackertk/blob/master/wikipics/CP2102.png)

Step 3:
 The ESP8266 has a CH_PHD pin that needs input power. Don't ask me why, but it does. I soldered a wire from the power pin to the CH_PHD pin.

Step 4:
 Before interacting with your ESP8266 you'll need a few pieces of software. I can't credit these guys enough! Awesome developers and so glad they made the ESP8266 so easy to work with.

Peter Jennings: This guy is amazing. He has a FANTASTIC quickstart write up on how to get the ESP flashed, and loaded with LUA scripting language. LUA is much easier to work with than the firmware shipped on the ESP. Link to the quickstart below. You can pretty much follow the quick start to get everything loaded but I ran into a few snags to start off. You'll need LuaLoader from his website.

Referenced in the QuickStart for the ESP8266 is nodemcu. Again, can't credit these guys enough for all they contribute! You'll need the latest firmware and flasher.exe on nodemcu's github page.

http://benlo.com/esp8266/esp8266QuickStart.html

https://github.com/nodemcu/nodemcu-firmware

https://github.com/nodemcu/nodemcu-flasher

Step 5:
 Ok, now that you have the software and the hardware we are ready for the fun part. The ESP8266 is 3.3volts, not 5v! This isn't a problem if you have the correct serial adapter that can provide that power. The CP2102 advertised 3.3vots, and indeed had it on the adapter, but you had to make a solder bridge to chose between 5volts or 3.3volts. If you know this, no problem, but the adapter came with zero instructions. Lucky I read a ton on this device and felt confident that I could make it work. 

I unpackaged the adapter and plugged it into my windows 7 64bit PC. The PC immediately recognized the device. GOOD, Check...

I put my Voltmeter across V+ and GND, expecting zero volts as I had not yet made the solder bridge. To my surprise, I received 5volts. After some tinkering, I gave up and pulled the header pin from the V+ and soldered to the 3.3 volt breakout on the board.

Now, armed with 3.3 volts, I attached my ESP8266 to the 3.3volt input power and the GND pin. The ESP lit up and booted, however my PC lost the serial adapter! After a few ties to get the 3.3volt output pin to power the ESP and stay connected to my PC, I gave up... My work around was two AA batteries in series connected to the power and GND pin of the ESP for an external power source. This in the end, worked very well. Go ahead - JUDGE ME - I regret nothing!

![AA](https://github.com/badbeef67/laptrackertk/blob/master/wikipics/AA.png)

Attach the RX, TX , and the GND from the serial adapter to the ESP8266 next. I tried only the RX, TX pins and found that the GND was needed to be attached to the Negative side of the AA batteries to get the ESP to echo my requests. I suspect it needed the same GND for reference voltage or something.

Cross your fingers, Attach the Serial adapter to PC, and launch LuaLoader and set the baud rate. With any luck you can send an AT command and receive an OK... If so, congratulations! The ESP is up and running with its default firmware and now thinks you're its mother.

Step 6:
 Ok, now that the hardware is working with the software its time to build our Frankenstein. The default firmware isn't suitable to our needs as a transponder and needs some smarts... <-- I will not be offended of someone proves me wrong...

Close LuaLoader. Remove power from the ESP and connect the GPIO to GND to enter flash mode. This is required to get the new firmware on the ESP. Power back on, launch nodemcu-flasher and choose the correct COM port, baud rate and latest firmware you've already downloaded See Step 4. If all goes well, the firmware will start loading. When done flashing remove GPIO from GND and power off the ESP.

Launch LuaLoader, and power the ESP back on. Select the correct COM port, baud rate and hit enter a few times and then hit the Heap button on the right. The ESP should echo back some info. If all is well you are ready to load the script file that will be used to sense GPIO high or low, and send the ESP's ChipID to the server where LapTrackerTK is listening.

Step 7:
 The ESP uses 802.11 Wi-Fi for connectivity. You'll need a wireless router or access-point, broadcasting a network for the ESP to connect to. The nice thing that the ESP does is remember the settings you configure and is persistent through reboots. I happened to have a WRT54G router laying around that I setup with a dedicated SSID called ... you guessed it ... LapTracker.

LuaLoader has buttons on the right to set your SSID, and PSK password. I don't recall all the specs on the ESP for what encryption levels it supports. I think my access-point is configured for WPA2 PSK. Set the SSID, and PW for your setup. You'll also need DHCP on the network your connecting to so that the ESP can be assigned an IP.

Once you have your ESP connected to your SSID, press the GetIP button on the right to pull an IP from DHCP and be displayed on the screen. At this point, if your PC is connected to the same network, you should be able to ping the ESP.

Step 8:
 The ESP running LUA firmware tries to run init.lua at startup. There are some features that persist outside of init.lua (like Wi-Fi SSID), but I simply didn't dive deep enough to find any of that, we need to stay focused here to get what we want done!

LuaLoader allows you to upload files from your PC, to the ESP. Knowing that the ESP will fire off init.lua at boot, we can upload a new init.lua and have it do our bidding. Upload two files with the context below. init.lua and sendid.lua

github link here

!!Update!!- New files are posted for completed transponder, the files below have been renamed with '3SecDelay'. Be careful which ones you use for your initial setup...

init.lua:

```
    tmr.alarm(0,3000,1,function() dofile('sendid.lua') end)
```

sendid.lua:

`    
function check_pin(pin)
`
`
        pinValue = gpio.read(pin);
`
        `id = node.chipid()`
        `if pinValue == 1 then`
            `conn=net.createConnection(net.TCP, 0);`
            `conn:on("receive", function(conn, payload) print(payload) end);`
            `conn:connect(65000,'192.168.1.254');`
            `conn:send(id);`
            `conn:send("\r");`
        `else`
        `end;`
    `end;`
    `gpio.mode(3, gpio.INPUT);`
    `check_pin(3);`

Couple of things to note here... These are test scripts, as I'm currently proveing this concept... <you fools!=""> . This init.lua waits 3 seconds, then runs the sendid.lua file. In reality, we want the script to be running way more often than that, as the RC car will be running at 20-30MPH down the track. The GPIO pin will be triggered by a magnetic switch which pulls GPIO to low when the car runs over an embedded magnetic field across the start finish line. <thats the="" idea="" anyway=""> . So 3 seconds is no good in reality, but I strongly suggest leaving the 3 seconds there until you have a good working ESP, calling out to the LapTrackerTK server sitting on the same network, then dial it down from there.. !Update! See [ESP8266 Part2]

Also, the sendid.lua script is sending to a IP Address of 192.168.1.254. I simply setup my LapTrackerTK server on the same network with a static IP of 192.168.1.254. I suppose you could use DNS or something different if you want ~ I simply don't care how you live your life ~.

The script above is set to read GPIO pin and if its read as High, the ChipID will be sent to the server. Again, in reality, we should be doing so if GPIO is low. !Update! See [ESP8266 Part2]

Step 9:
 Now you should have the following: Scripts are loaded on ESP, Your Wi-Fi is working, You have a PC connected to that network running LapTrackerTK with the correct serverside IP configured. With all that in place reboot the ESP. Every 3 seconds the ChipID will be sent to LapTrackerTK and all is right in the world.

If something goes wrong with the scripts on the ESP, you can interrupt the script by hitting the tmr.stop button on the right pane in LuaLoader. This will stop the 3 second delay (or whatever the delay is you have set) and allow you to adjust the files on the ESP.

FUTURE:
 In the near future I hope to have my reed switch sensors soldered to a board and ready to be connected to the ESP. For in RC car power I'm not going to get cute and try to step down from the 7.2 volts to 3.3, just going to stick with a couple of AA's for now. There are other options I'm exploring... Once I have the reed sensors connected I'll modify the scripts and update.

## ESP8266 Part 2

We left off with a ESP8266 sending its ChipID every 3 seconds to our server with LapTackerTK running. This is great but now we will complete the build of the transponder so the ESP8266 will send that ID when it has sensed that the car has crossed a magnetic strip.
1.Hardware - I went onto that big online retailer that ships in two days and found some Reed Switches, Soldering Board, and some Magnets. 

I tried to get reed switches that were as sensitive as possible. I ended up with: Amico 10 Pcs MKA-10110 10-15AT Magnetic Sensor N/O SPST Contact Reed Switches. These seem to be working well so far.

![reed](https://github.com/badbeef67/laptrackertk/blob/master/wikipics/reedswitch.jpg)

The solder board was just something cheap and random that would work. Vktech 5pcs 6x8cm Double-Side Prototype PCB Universal Printed Circuit Board.

![Board](https://github.com/badbeef67/laptrackertk/blob/master/wikipics/Board.jpg)

![board and reads](https://github.com/badbeef67/laptrackertk/blob/master/wikipics/board_and_reeds.png)

I needed a good strong magnet to trigger the reed switch. 6 Neodymium Magnets 1 x 1/4 x 1/4 inch Bar N48. These seem to work really well. If we build a raised track we can inlay these into the plywood. I've seen the flexible magnetic strips but I don't know if those will work. Testing needed...

![Neodymium N48 Magnets](https://github.com/badbeef67/laptrackertk/blob/master/wikipics/n48mag.png)

1.I broke the PCB board with a utility knife and some pliers. Then carefully bent the reed leads to slip into the holes.

![ah-snap](https://github.com/badbeef67/laptrackertk/blob/master/wikipics/board_cut.png)


2.Solder the reed switch and extend some wires. I'm not getting cute here, just quick and dirty. One end of the leads should connect to your GND on the ESP8266. The other, to GPIO0. I soldered from the top of the unit to keep the pins usable for flashing etc...

![soldered](https://github.com/badbeef67/laptrackertk/blob/master/wikipics/reed_soldered.png)

3.Connect the other end of the cables to the ESP8266. Any electrical engineers out there, Avert your eyes, I'm not using any 'pull up resisters'. I'm keeping it simple...

![wiring](https://github.com/badbeef67/laptrackertk/blob/master/wikipics/reed_wiring.png)


4.Complete!?... Hold you horses there cowboy.

![complete](https://github.com/badbeef67/laptrackertk/blob/master/wikipics/complete.png)


5.The first post was a proof of concept for the ESP8266. The Lua code on the ESP8266 would run every 3 seconds and send the ChipID to the server. Now the code needs to read a GPIO pin and see if its high or low. The pin I set to read is GIPO0, which is usually pulled high. When the reed switch passes over the magnetic field the pin is pulled to ground and is read as low. The init.lua and sendid.lua scripts both need to change in order to make this happen. Here is the new code


init.lua - Change the time from 3000ms to 25ms. Once I get this transponder in a car and get some laps under it this value might change. Is working though at the moment.

init.lua:

tmr.alarm(0,25,1,function() dofile('sendid.lua') end)


sendid.lua - The GPIO0 ping is pin 3. When the pin is read as Low, the chipID will be sent. The pin is set to high in code if its not physically pulled low by the reed switch. This is essential as the ESP8266 remembers what the pin setting is, regardless whether you do this in code, or physically pull the pin High or Low.

sendid.lua:

function check_pin(pin)
    pinValue = gpio.read(pin);
    id = node.chipid()
    if pinValue == 0 then
        conn=net.createConnection(net.TCP, 0);
        conn:on("receive", function(conn, payload) print(payload) end);
        conn:connect(65000,'192.168.1.254');
        conn:send(id);
        conn:send("\r");
        gpio.write(3, gpio.HIGH)
    else
    gpio.write(3, gpio.HIGH)
    end;
end;
gpio.mode(3, gpio.INPUT);
check_pin(3);

1.Once the scripts are loaded, you are now finished and have a working transponder. Check out this video that I whipped up one handed! I suggest when you load the scripts that you stick with a high timer on the init.lua until your certain that everything is working.

https://youtu.be/RX9T6FNG6qg

## ESP8266 Part 3

The Proof of Concept is going well! The ESP8266 is now a working transponder, sending its ChipID when the reed switches tripped to LapTrackerTK program over Wi-Fi! Exciting stuff. Up to this point I’ve been powering the ESP with two AA 1.5 volt batteries in parallel. I know you all judged me and in retrospect I'm regretful. So, its time to fix that...

![batteries](https://github.com/badbeef67/laptrackertk/blob/master/wikipics/Capture3.jpg)

The ESP8266 is a 3.3 volt device. The usable voltage is something like 1.7-3.5 volts. There are plenty of 3.7 volt LIPO's online for pretty cheap but I wanted to avoid batteries all together. One less thing to charge or go buy packs of. The ESP is considered a low power device, however real world experience has shown that when the device sends vi Wi-Fi the power consumption increases, killing battery life.

Expectations of the ESP being powered by the RC Car somehow was initially daunting. The NiMH 6Cell battery is 7.2volts, and is variable as its drawn down by the car. The electronic speed control on the other hand connects to the Radio Receiver which has several channels available. My receiver has 3 channels, however I’m only using 2. One to the electronic speed control (which also powers the receiver) and one to my steering servo. That leaves an unused channel ripe for the picking.

I had an old steering servo that was heavily damaged. I cut the wire and used that as my power connector to the receiver. I'm sure they are plentiful and cheap online. Looks like they are 100mm connectors

![leads](https://github.com/badbeef67/laptrackertk/blob/master/wikipics/Capture2.jpg)

Looking up the specs on the receiver, its 5Volts output at 2Amps. Plenty of power for the ESP. My initial thought was to build a "series resistor voltage splitter". I couldn't find the total resistance of the ESP online. My ohm meter didn't give an accurate reading either but a little trial and error I ended up figuring the ESP was at 60 ohms. I ended up with a 12 ohm resistor in line with the power input, but I could only manage to drop just over 1 volt on the resistor. An increase in that resistance value did something weird and would cause the resistor to drop over 4 volts and start heating up. Anyway, even with the ESP running at the high end of 3.9 volts, it did power on! Success! oh but its UGLY! This wouldn't do, so I started poking around and reading some forums. Eventually I figured I needed a Linear Voltage Regulator.

I ended up sourcing the 3.3Volt regulator from Adafruit. Pretty straight forward. 4-15volts input, a few capacitors, and stable 3.3volts output!
http://www.adafruit.com/products/2165

![no batteries](https://github.com/badbeef67/laptrackertk/blob/master/wikipics/Capture.jpg)


I cut some PCB board and played around with a layout. The PCB board I have is more breadboard than PCB. To make the connection between the components required either a solder bridge, wires, or some other conductor. I don't have the greatest wire sitting around either, so I opted to layout the components in a way that will allow connections using the leads of the components, either cut and soldered or bent over. Not super clean but will do the trick for now.

![layout](https://github.com/badbeef67/laptrackertk/blob/master/wikipics/Untitled.png)
![ESP1](https://github.com/badbeef67/laptrackertk/blob/master/wikipics/Capture4.jpg)
![ESP2](https://github.com/badbeef67/laptrackertk/blob/master/wikipics/Capture5.jpg)
![darkside](https://github.com/badbeef67/laptrackertk/blob/master/wikipics/Capture6.jpg)

Once everything was in place, I plugged in the connector to the receiver and fired it up. Success! Reading 3.3Volts, no overheating, and no need for any additional batteries. 

## ESP8266 Part4 - Infra-red
So far, LapTrackerTK has proven it works. The ESP8266 has proven it works. The reed switch trigger, also, works... However, there is some room for improvement. The reed switch will work fine with a RC Car, that is low to the track surface within about 2-3 inches from the magnet. That doesn't work well with any off-road vehicle, or for that matter, one in the air.

The thought crossed my mind to use infra-red instead of the magnet. Some quick research lead me to adafruit.com and sparkfun.com which great tutorials on how to make IR work with various projects. Reading through these made my head spin a little, I didn't care about IR protocols, and sending data. Enter the IR light barrier.

Believe it or not, there are only three items needed to modify the triggering from the a reed switch to IR. 
 1.Vishay TSOP38238 IR Receiver,

![TSOP38238](https://github.com/badbeef67/laptrackertk/blob/master/wikipics/TSOP38238.jpg)

 This receiver has 3 legs. 'vcc' 'gnd' 'out'. When the receiver doesn't receive IR it will pass the input voltage to the 'out' pin. The vcc (input voltage), and gnd (ground) are self explanatory. The 'out' (output) pin will be attached to the ESP8266 GPIO0 pin (just like the reed switch). Now when the TSOP38238 doesn't see IR, it passes 3.3volts to GPIO0 and will read as a 'HIGH' value. When the TSOP38238 senses an IR beam, it will switch the output leg to 0 volts. The GPIO0 pin now reads low. This is the same logic as with the previous set-up with the reed switch. No changes are needed to the ESP! ~but I'm such a liar~...

I put some of my perfboard and mounted the TSOP, soldered, and scripted some Cat5 cable of its twisted pair.
![TSOP](https://github.com/badbeef67/laptrackertk/blob/master/wikipics/TSOP.jpg)

Here is a horrible picture of the other end. The point being gnd goes to ground, vcc to the 3.3volt linear voltage regulator, and the out to the GPIO0 pin.

![TSOP-GPIO](https://github.com/badbeef67/laptrackertk/blob/master/wikipics/ESP.jpg)

![ESP_IR](https://github.com/badbeef67/laptrackertk/blob/master/wikipics/ESP_IR.png)

1 1/2. ESP8266 re-program:

![ESP8266-blackbaby](https://github.com/badbeef67/laptrackertk/blob/master/wikipics/backinblack.jpg)

 Ok, so I lied, the ESP does need a few changes to the Lua script. With the reed switch, I found that the reading off of the GPIO0 pin was 'sticky'. Meaning if I applied voltage to the pin, it would stick HIGH even after I removed the voltage source. When I pull the pin low to ground, it would stick to a LOW value. No biggy, I factored that in with the Lua script with an if, else, logic... HOWEVER, with the new IR TSOP38238 we are no longer pulling the pin to ground, we're letting the TSOP send a high or low signal, which makes our lives easier.

Here is the new code. I changed the name of the script, but you can do whatever you feel like. I won't judge...

init.lua:
`
tmr.alarm(0,50,1,function() dofile('sendid_ir.lua') end)
`

Sendid_ir.lua:
`
function check_pin(pin)
    pinValue = gpio.read(pin);
    id = node.chipid()
    if pinValue == 0 then
        conn=net.createConnection(net.TCP, 0);
        conn:on("receive", function(conn, payload) print(payload) end);
        conn:connect(65000,'192.168.1.254');
        conn:send(id);
        conn:send("\r");
    end;
end;
gpio.mode(3, gpio.INPUT);
check_pin(3);
`

2.IR LED:

![IR LED](https://github.com/badbeef67/laptrackertk/blob/master/wikipics/led_ir_1.jpg)

 The IR LED is like any light emitting diode, however it emits in the near infra-red spectrum (940nm). Our eyes can't see infra-red light, however our digital cameras somehow magically can. Must be unicorns and rainbows in the cannon factory?

![Unicorn](https://github.com/badbeef67/laptrackertk/blob/master/wikipics/unicorn.jpg)

 Anyway, two things about LED's. They are polarity specific, and they have strict limits on max current. Putting them in backwards typically won't result in rendering an LED unusable, however attaching them directly to a battery without a resistor in series to limit the current will... I learn the hard way.

3.Something to modulate the LED!

![Adruino](https://github.com/badbeef67/laptrackertk/blob/master/wikipics/Arduino.jpg)

 The IR Receiver is 'tuned' to a specific carrier frequency of 38kHz. What does that mean you ask? Infra-red is all around us and can be generated by different sources like florescent lights and the sun, the big yellow one is the sun. By turning the LED on and off REALLY fast we can filter out those other pesky sources of IR. We need to modulate the IR LED to trigger the IR Receiver. A 555 timer should work, and if you have the means, go for it. I didn't, but had a buddies Arduino laying around.

I set-up the Arduino software on my PC and loaded up the drivers. I followed the instructions here to use the PWM to modulate the signal to the IR LED
https://www.arduino.cc/en/Tutorial/SecretsOfArduinoPWM

Because I'm a nice guy, here is all you need in the Arduino code.
'
const long IR_CLOCK_RATE = 38000L;

#define pwmPin 11   // IR Carrier

void setup()  {
  TCCR2A = _BV(WGM21) | _BV(COM2A0);
  TCCR2B = _BV(CS20);
  OCR2A = (F_CPU/(IR_CLOCK_RATE*2L)-1);
  pinMode(pwmPin, OUTPUT);
}

void loop ()
{
}
'

And that's it! With the IR LED now pulsing away at 38kHz when the IR Receiver sees that constant pulse, the out pin pulls to 0volts reading low. When outside of the barrier, the out pin reads 3.3 volts (in our case).

Here is a proof of concept video:
https://youtu.be/VN9oBPbAs5Q

Next I plan on building a row of IR LED's to make my barrier larger (across a RC Track). More to come on that.

## Parts List - Infra-red
Components and general cost:

Transponder
 ESP8266 - $3 (Ebay)
 3.3V 800mA Linear Voltage Regulator LD1117-3.3 TO-220 - $1.25 (Adafruit)
 10uF 50V Electrolytic Capacitors - 10 pack - $1.95 (Adafruit)
 0.1uF ceramic capacitors - 10 pack - $1.95 (Adafruit)
 VISHAY SEMICONDUCTOR TSOP38238 IR RECEIVER, 45M, THROUGH HOLE 5 pieces - $9.95 (Amazon)
 Remote Control Female to Male Servo Extension Cable Wire - 10 pack - $3.57 - (Amazon)
 Circuit Board - $1
 Miscellaneous - Solder, Wire $1

IR Barrier:
 Super-bright 5mm IR LED (25 pack) - $7.95 
 E-Projects - 330 Ohm Resistors - 1/4 Watt - 5% - 330R (25 Pieces) - $3.72 (amazon)
 2n2222 transistor 20pack - $2.50 (ebay)
 Arduino Uno - $8 (Ebay)

Other:
Access Point
PC running LapTrackerTK
 CP2102 Module USB 2.0 to TTL 6PIN Serial Converter - $6 (amazon)
see wiki as I don't nessesarly suggest using this one
