# Printer RPT008 from manufacturer: 3nStar USB interface

### binacle day 1

When using usb4javax, trying to connect to the printer via USB interface raised the error:

` javax.usb.UsbPlatformException: USB error 12: Can't open device Operation not supported or unimplemented on this platform `

To solve it 
 I had to download Zadig from https://zadig.akeo.ie/#google_vignette. This USB driver is required for usb4java to work on windows.

<img src="https://github.com/raulest50/WikiResources/blob/main/zadig_1.PNG" width="600" height="280" />

The USB device with
Id Vendor = 0x067b
Id Product = 0x2305
corresponds to the 3nstar printer RPT008.

once the driver was installed the error in the NetBeans console was gone.

the info was obtained from:
forum:
https://usb4java.narkive.com/6VRhGzi0/libusb-error-4-and-javax-usb-error-12 

official page. see section: I can't open my USB device on Windows. Why?
http://usb4java.org/faq.html


### binacle day 2

usando usb4javax no logre la comunicacuib, anque todo lo anterior funcionaba bien, cuando llegaba la hora de enviar bytes, see quedaba corriendo indefinidamente y no funcionaba.

La mejor solucion fue instalar el driver para windows en la pagina official del fabricante y usar el viejo metodo de printer Services.


Pagina official donde se encuentran drivers y set de commandos entre otros datos:

https://3nstar.com/producto/3nstar-rpt008-80mm-direct-thermal-receipt-printer/?lang=es



