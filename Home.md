_The following tutorial is based on Microsoft Windows._

1. You will need a USB Memory Stick with at least 16GB of storage
2. Download the Windows Imager program -> [imager_latest.exe](https://downloads.raspberrypi.org/imager/imager_latest.exe)
3. Download the SMEMA Adaptor Imager file -> [adaptor-imager-1-0-2.img.gz](https://github.com/Industry4/SMEMA-Adaptor-Imager/releases/download/1.0.2/adaptor-imager-1-0-2.img.gz)
4. **Warning:** The USB Memory Stick will be wiped of all data.
5. Install & Run the `imager_latest.exe`.
6. Raspberry Pi Device Option: select `No Filtering`.
![image](https://github.com/Industry4/SMEMA-Adaptor-Imager/assets/14904422/67ff8e64-faf5-46fb-a4df-92528812ef9c)
7. Operating System Option: select `Use custom`.
![image](https://github.com/Industry4/SMEMA-Adaptor-Imager/assets/14904422/b6de2a5b-0f75-4573-973c-f2f41eea18d3)
8. Navigate to the download location of the `adaptor-imager-1-0-2.img.gz`, click Open.
9. Storage Option: select the USB Memory Stick.
10. Click `Next`.
11. Once write is completed, remove, and reinsert the USB Memory Stick into your Windows PC, an `Boot` drive should appear in 'My Computer'.
12. Insert the USB Memory Stick into the Blue USB port of the Adaptor. 
13. **Wait. A Slow-Flash Red will occur while the file system is expanded.**
14. **After a while the LEDs should Fast-Flash Red and Green.**
15. Press the Button to shut down the Adaptor.

You are now ready to conduct a Operating System Image upgrade:

* For a [SMEMA Ethernet Adaptor](https://github.com/Industry4/SMEMA-Ethernet-Adaptor/wiki/Operating-System-Image)
* For a [SMEMA Hermes Adaptor](https://github.com/Industry4/SMEMA-Hermes-Adaptor/wiki/Operating-System-Image)



