The LesveDomeNet dome control is based on a USB I/O controller, 2 relays, an azimuth sensor and a home position switch.

# Architecture

TBD - When I figure things out I will replace the following architecture overview image (taken from)  [the LesevDom main page](https://www.morningstarobs.com/dome-automation.html) with a drawing of my own, something that is specific to my setup.

![Architecture Overview](Architecture_Overview.JPG)


**Reference**

* [This page](https://www.morningstarobs.com/dome-automation.html) provides some details of Morning Star's efforts in automating his Exploradome using the LesveDome system



# USB I/O controller

* [Velleman K8055N Usb Experiment Interface Board](https://www.amazon.com/Velleman-K8055N-Experiment-Interface-Board/dp/B0088I0OEI/ref=sr_1_1?ie=UTF8&qid=1518307972&sr=8-1&keywords=Velleman+K8055N)
  * Order 2/10/2018 - Amazon Order Number: 114-5722661-4746627
* [Velleman VM110N Usb Interface Card Module](https://www.amazon.com/Velleman-VM110N-Interface-Card-Module/dp/B007OWQ23Q) - this is the same as the K8055N but comes assembled!

# Relays

TBD


# Azimuth sensor / encoder

TBD - DIY azimuth sensor information is on the [LesveDomeNet site](http://www.dppobservatory.net)

Or I could use an **Encoder**

* [EM14 Encoder  652-EM14A0D-C24-L08N](http://www.mouser.com/search/ProductDetail.aspx?r=652%2dEM14A0D%2dC24%2dL08N)
  * see [msg in yahoo group on this topic](https://groups.yahoo.com/neo/groups/lesvedome/conversations/messages/3611)
  * 12" Ribbon Cable
        652-H-290-2
        MFG Part No:H-290-2
        H-290-2
        Bourns Ribbon Cables / IDC Cables
         TARIC:8538909999 ECCN:EAR99 COO:MX



# Home position switch

* [Velleman HAA27 Reed Switch](https://www.amazon.com/Velleman-HAA27-Reed-Switch-Alarm/dp/B004XZQK98/ref=sr_1_1?ie=UTF8&qid=1518308773&sr=8-1&keywords=HAA27)
  * Order 2/10/2018 - Amazon Order Number: 114-3425971-1235442


# Dome drive

**Motor**

Looking to repurpose a use motor:

| Attribute             | Value             |
|-----------------------|-------------------|
| Type                  | 24A4BEPM-3F       |
| Voltes                | 130 (ac or dc?)   |
| HZ:                   | DC, FF 1.0        |
| A                     | 0.48              |
| HP                    | 1/17              |
| Ratio                 | 5.1               |
| RPM                   | 500               |
| Torq                  | 5.2 lb-in         |

  * [specs plate image](https://photos.app.goo.gl/ujbp5TPfqTachaE43) taken from the side of the motor
  * [full image of the motor](https://photos.app.goo.gl/x4T6hj4Hzk6cZoyE3)




**Reference**

* Related CN post: [Dome rotation what motor size do I need?](https://www.cloudynights.com/topic/607343-dome-rotation-what-motor-size-do-i-need/)
* Motor alternatives if things don't workout:
  * [PN00113 - 5 RPM High Torque Conveyor and Rotisserie Gear Motor 12V DC Reversible](https://makermotor.com/5-rpm-high-torque-conveyor-and-rotisserie-gear-motor-12v-dc-reversible/)
  * [motor sprocket](https://makermotor.com/sprocket-for-pn01007-and-pn01107-series/)



# Software

I am using the [LesveDome System](http://www.dppobservatory.net/DomeAutomation/DomeDriver.php)

* For help download the [LesveDomeNet chm doc file](docs/LesveDomeNet/LesveDomeNet.chm). Before you can view it you must right-click->properties and select **unlock**
  * here is a [pdf version of the help](http://www.dppobservatory.net/DomeAutomation/LesveDomeNet.pdf)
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


# Miscellaneous

* [Lessons in Electric Circuits](https://www.allaboutcircuits.com/textbook/)
* [How to meter check a diode](https://www.allaboutcircuits.com/textbook/semiconductors/chpt-3/meter-check-of-a-diode/)
