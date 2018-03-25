The LesveDomeNet dome control is based on a USB I/O controller, 2 relays, an azimuth sensor and a home position switch.

# Architecture

TBD - When I figure things out I will replace the following architecture overview image (taken from)  [the LesevDom main page](http://www.dppobservatory.net/DomeAutomation/DomeDriver.php) with a drawing of my own, something that is specific to my setup.

![Architecture Overview](Architecture_Overview.JPG)


**Reference**

* [Ed Plumer's Modification to LesveDome](http://eplumer.blogspot.com/2010/01/observatory-gets-automated-dome.html)
* [Charles Harrow Schema](http://www.dppobservatory.net/DomeAutomation/Schematic.pdf)
* [This page](https://www.morningstarobs.com/dome-automation.html) provides some details of Morning Star's efforts in automating his Exploradome using the LesveDome system



# Software

* For help download the [LesveDomeNet chm doc file](docs/LesveDomeNet/LesveDomeNet.chm). Before you can view it you must right-click->properties and select **unlock**. Here is a [pdf version of the help](http://www.dppobservatory.net/DomeAutomation/LesveDomeNet.pdf)
* LeveDomeNet_Readme.txt

      LesveDomeNet is installed as an ASCOM dome in the  directory

      C:\Program Files (x86)\Common Files\ASCOM\Dome\ASCOM.LesveDomeNet

      The following files will work in the background, they have no visible application windows

	    ASCOM.LesveDomeNet.exe          the local server
	    ASCOM.LesveDomeNet.Dome.dll     the dome driver
	    ASCOM.LesveDomeNet.Switch.dll   the switch driver
	    K80XX_Driver.dll                a utility file for the local server
	    K8055D.dll                      the K8055 driver provided by Velleman

      A Graphical User Interface application to access the LesveDomeNet driver

	    ASCOM.LesveDomeNet.UserInterface.exe

# Electronic Schema

I plan to use the ELK relays as shown in [Ed Plumer's blog post](http://eplumer.blogspot.com/2010/01/observatory-gets-automated-dome.html)

![Component Schema](ComponentSchema.JPG)
> This illustration is takne from my [EasyEDA Drawing](https://easyeda.com/editor#id=6b21021f7df346c48fed6a7d52815dd5)


![Electronic Scheam](ElectronicSchema.JPG)
> This illustration is taken from my [Dome Automation Deck](https://docs.google.com/presentation/d/1IsdqK1QW8nvVLX0sG8YhwG0esepRR_Ro3I8UQupZdyE/edit?usp=sharing)

** Based on Ed Plumer's Schema**
![edplumer schema](EdPlumerSchema.jpg)
> Adapted from [Ed Plumer Schema](http://eplumer.blogspot.com/2010/01/observatory-gets-automated-dome.html)
# USB I/O controller


**K8055N Connection Schema**

![K8055n-connection-schema.JPG](K8055n-connection-schema.JPG)
> Taken from the [illustrated user manual](https://www.velleman.eu/downloads/0/illustrated/illustrated_assembly_manual_k8055n-uk.pdf)

* [Velleman K8055N Usb Experiment Interface Board](https://www.amazon.com/Velleman-K8055N-Experiment-Interface-Board/dp/B0088I0OEI/ref=sr_1_1?ie=UTF8&qid=1518307972&sr=8-1&keywords=Velleman+K8055N)
  * Order 2/10/2018 - Amazon Order Number: 114-5722661-4746627
* [Velleman VM110N Usb Interface Card Module](https://www.amazon.com/Velleman-VM110N-Interface-Card-Module/dp/B007OWQ23Q) - this is the same as the K8055N but comes assembled!



**Digital Input Channels**

* **Input-1** - Azimuth Sensor “CCW motion”
* **Input-2** - Home position switch
* Input-3 - Scope turned on bit
* **Input-4** - Dome Motor direction
* **Input-5** - Azimuth Sensor “CW motion”

**Digital Output Channels**

* **Output-1** - Dome Motor ON/OFF
* **Output-2** - Dome Motor direction CW CCW
* Output-3 - Scope On  - controlled by "Switch" driver as Switch #1
* Output-4 - Scope Off - controlled by "Switch" driver as Switch #1
* Output-5 - Shutter Motor ON/OFF
* Output-6 - Shutter Open/Close. Open when relay is active
* Output-7 - Ch#7 auxiliary relay - controlled by "Switch" driver as Switch #3
* Output-8 - Dead Man Switch

> *More detail about inputs and outputs can be found in the [Lesve Doc](http://www.dppobservatory.net/DomeAutomation/LesveDomeNet.pdf) on page 15.*
>
>Note: Only the bold I/O channels noted above are used in my application.


# Relays

I plan to use the ELK relays as shown in [Ed Plumer's blog post](http://eplumer.blogspot.com/2010/01/observatory-gets-automated-dome.html).  

* [ELK-912 Relay](https://www.elkproducts.com/product-catalog/elk-912-compact-relay-module-12-volt-dc-coil) - Single switch used to control dome motor on/off
* [ELK-924 Relay](https://www.elkproducts.com/product-catalog/elk-924-sensitive-relay) - Two switches used to control dome Motor direction CW CCW

# Azimuth sensor / encoder

I am using the following encoder and cable for my azimuth sensor:

![EM14 Encoder](EM14-Encoder.JPG)

* [EM14A0D-C24-L008N Encoders 1/4"FLAT 8PPR](https://www.mouser.com/ProductDetail/652-EM14A0D-C24-L08N)
* [652-H-290-2 Ribbon Cables / IDC Cables EM 14 Cable](https://www.mouser.com/ProductDetail/?qs=aDvfjW3Ju8tjDoRkp%252b5DDQ%3d%3d)
* Ordered on 3/42018 from [Mouser](https://www.mouser.com) (Order Number: 13726326)
**Reference**
* DIY azimuth sensor information is on the [LesveDomeNet site](http://www.dppobservatory.net)
* see [msg in yahoo group on this topic](https://groups.yahoo.com/neo/groups/lesvedome/conversations/messages/3611)




# Home position switch

* [Velleman HAA27 Reed Switch](https://www.amazon.com/Velleman-HAA27-Reed-Switch-Alarm/dp/B004XZQK98/ref=sr_1_1?ie=UTF8&qid=1518308773&sr=8-1&keywords=HAA27)
  * Order 2/10/2018 - Amazon Order Number: 114-3425971-1235442


# Dome drive RPMs

The dome drive system is made up of a motor with a *driver* sprocket that is connected by chain to a *driven* sprocket attached to a caster wheel.  The dome is resting on three caster wheels so that when one turns the dome will rotate. The following picture illustrates the setup:

![Dome Drive System](DomeDriveSystem.JPG)
> This illustration is taken from my [Dome Automation Deck](https://docs.google.com/presentation/d/1IsdqK1QW8nvVLX0sG8YhwG0esepRR_Ro3I8UQupZdyE/edit?usp=sharing)


* **Sm** - Sprocket attached to motor drive shaft,  9 Teeth
* **Sw** - Sprocket attached to 5” caster wheel used to drive the dome, 25 teeth
* **D** - The observatory dome, 11.5 ft diameter
* **Rm** - Rotation of motor drive shaft
* **Rw** - Rotation of drive wheel
* **Rd** - Rotation of dome

Below shows how to compute the ratio of **Rm** to **Rd** so dome speed can be computed given a certain motor speed.


>
>     The rotation ratio of the sprocket on the motor (Sm)
>     to the sprocket on the wheel (Sw)
>     Given: Sm - 9 teeth, Sw - 25 teeth ()
>
>            driven      Rw      25
>            ------  =  ---- =  ----
>            driver      Rm      9
>            
>            For each 25 turns of the motor the caster wheel turns 9 times
>
>      The rotation ratio between the wheel and the dome
>      Given: As seen by observation; The wheel turns 27 times
>             for each complete spin of the dome
>
>            driven      Rd      27
>            ------  =  ---- =  ----
>            driver      Rw      1
>
>            For each 27 turns of the wheel the dome turns once
>             
>
>     Combine the two ratios
>
>            driven      Rd      25     27     675     75
>            ------  =  ---- =  ---- * ---- = ----- = ---- = 75
>            driver      Rm      9      1       9       1
>
>            For each 75 turns of the motor to dome turns once     
>
>     Compute Dome RPM using Rd:Rm from above
>     and at 12 Volts the measured motor speed is 10.5 RPM
>     Given the dome is larger we divide
>
>             Dome RPM = (10.5 / 75)
>                      = 0.14 RPM
>
>            The dome rotates about a tenth of a turn every minute
>
>     Final - Dome RPM = 0.14 RPM
>           - it will take about 7 min to turn once

# Dome drive components

**Motor Sprocket (Sm)**

The sprocket that came with the motor will not work with a bike chain so I am going to get the following from [McMasters-Carr](https://www.mcmaster.com/):

![](SprocketMotor.JPG)
* [Roller Chain Sprocket
for ANSI 40 Chain, 9 Teeth, for 5/8" Shaft Diameter](https://www.mcmaster.com/#6280k632/=1c1m9r7)

**Caster Wheel Sprocket (Sw)**

The guy over at [Wheeliefunbikes.com](http://wheeliefunbikes.com/) gave me an old bike sprock from his parts pile.  So I think the following is correct:
* Number of teeth: 25
* Old bike part
* Fits ANSI #40 with 1/2 in pitch (this is what I believe a bike chain to be)

**Motor**

Looking to repurpose a use motor:

| Attribute      | Value             |
|----------------|-------------------|
| Type           | 24A4BEPM-3F       |
| Volts          | 130 AC or DC?     |
| HZ:            | DC, FF 1.0        |
| A              | 0.48              |
| HP             | 1/17              |
| Ratio          | 5.1               |
| RPM            | 500               |
| Torq           | 5.2 lb-in         |

  * [specs plate image](https://photos.app.goo.gl/ujbp5TPfqTachaE43) taken from the side of the motor
  * [full image of the motor](https://photos.app.goo.gl/x4T6hj4Hzk6cZoyE3)

**Reference**

* Related CN post: [Dome rotation what motor size do I need?](https://www.cloudynights.com/topic/607343-dome-rotation-what-motor-size-do-i-need/)
* Motor alternatives if things don't workout:
  * [PN00113 - 5 RPM High Torque Conveyor and Rotisserie Gear Motor 12V DC Reversible](https://makermotor.com/5-rpm-high-torque-conveyor-and-rotisserie-gear-motor-12v-dc-reversible/)
* There is some useful information about how powerful your motor needs to be in this link. http://www.geckodrive.com/support/choosing-a-drive.html
* [motor sprocket](https://makermotor.com/sprocket-for-pn01007-and-pn01107-series/)
* [10 tooth sprocket search](https://www.google.com/search?q=10+tooth+sprocket&rlz=1C1NHXL_enUS735US735&oq=10+tooth+sp&aqs=chrome.0.0j69i57j0l4.4410j0j4&sourceid=chrome&ie=UTF-8)



# Miscellaneous

* Circuit Simulators
  * [electronic circuit simulator](http://www.falstad.com/circuit/) - the one that lets you "see" the current
  * [circut lab](https://www.circuitlab.com/) - on line simulator
  * [LTspice](http://www.linear.com/designtools/software/#LTspice)  is a high performance SPICE simulator,
  * [List of Circuit design / analysis / simulation software](http://www.circuitstoday.com/circuit-design-and-simulation-softwares)
* Wires:
  * I believe for the PBC I will be using `solid 20 gauge (0.32mm) hookup wire`
  * In [this video](https://www.youtube.com/watch?v=7a3dA4r8rxc) he is using `solid 30 gauge (0.25mm) rework wire`
  * see: [AWG chart](http://www.firemountaingems.com/resources/encyclobeadia/charts/6404) for sizes
* [How to solder grid style PCB](https://www.youtube.com/watch?v=_ypW45Y8VSs)
* [Lessons in Electric Circuits](https://www.allaboutcircuits.com/textbook/)
* [How to meter check a diode](https://www.allaboutcircuits.com/textbook/semiconductors/chpt-3/meter-check-of-a-diode/)
