# Printer RPT008 from manufacturer: 3nStar USB interface

When using usb4javax, trying to connect to the printer via USB interface raised the error:

`javax.usb.UsbPlatformException: USB error 12: Can't open device Operation not supported or unimplemented on this platform`

To solve it 
 I had to download zadig from https://zadig.akeo.ie/#google_vignette. This usb driver is required for usb4java to work on windows. 