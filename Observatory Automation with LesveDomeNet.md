The LesveDomeNet dome control is based on a USB I/O controller, 2 relays, an azimuth sensor and a home position switch.

# USB I/O controller

* [Velleman K8055N Usb Experiment Interface Board](https://www.amazon.com/Velleman-K8055N-Experiment-Interface-Board/dp/B0088I0OEI/ref=sr_1_1?ie=UTF8&qid=1518307972&sr=8-1&keywords=Velleman+K8055N)
  * Order 2/10/2018 - Amazon Order Number: 114-5722661-4746627


# Relays

TBD


# Azimuth sensor

TBD


# Home position switch

* [Velleman HAA27 Reed Switch](https://www.amazon.com/Velleman-HAA27-Reed-Switch-Alarm/dp/B004XZQK98/ref=sr_1_1?ie=UTF8&qid=1518308773&sr=8-1&keywords=HAA27)
  * Order 2/10/2018 - Amazon Order Number: 114-3425971-1235442


# Dome drive

TBD

# Reference

* For help download the [LesveDomeNet chm doc file](docs/LesveDomeNet/LesveDomeNet.chm). Before you can view it you must right-click->properties and select **unlock**
  * here is a [pdf version of the help](http://www.dppobservatory.net/DomeAutomation/LesveDomeNet.pdf)
* [Lessons in Electric Circuits](https://www.allaboutcircuits.com/textbook/)
* [How to meter check a diode](https://www.allaboutcircuits.com/textbook/semiconductors/chpt-3/meter-check-of-a-diode/)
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
