[![githalytics.com alpha](https://cruel-carlota.pagodabox.com/725ca2b507c1d85404803b081f882cab "githalytics.com")](http://githalytics.com/CoSys-Lab/dash7-ap-open-source-stack)


1. **Where can I set the logger options in the framework**

   d7aoss/framework/log.h
   
2. **What are the requirements for the PyLogger tool**

   You have to use python2, python3 is not yet supported. The requirements are in requirements.txt and can be installed using `pip install -r requirements.txt`

  Pip for windows can be installed from https://sites.google.com/site/pydatalog/python/pip-for-windows
   
3. **PyLogger tool under Mac OS X**

  Python is installed by default on OS X.
  
  To install pip you should open Terminal (located in /Applications/Utilities/) and run following command

  `sudo easy_install pip`

  Enter your password

  After the process completed, we'll use pip to install colorama & pyserial with following commands

  `sudo pip install colorama`

  `sudo pip install pyserial`

  To use the TTL-232R-3V3 serial cable, additional drivers should be installed from http://www.ftdichip.com/Drivers/VCP.htm

  Verify the installation by using `ls /dev/tty.*` 
  There should be an interface that starting with: "/dev/cu.usbserial"

  To run the pylogger, enter `python d7-oss-logger.py /dev/tty.usbserial-FTG7QFLS` 

  Make sure "/dev/usbserial-FTG7QFLS" matches the interface found in the previous command.

4. **Olimex drivers en Windows 8/8.1**

  Daar de Olimex drivers niet door Microsoft ondertekend zijn moet er kleine omweg genomen worden om deze te installeren. Volg onderstaand document. Dit is geschreven voor Windows 8 maar is mits wat zoeken ook bruikbaar voor 8.1
http://www.download.infobits.nl/win8_unsigned_driver.pdf