## Software
- Live stream data 
  - Make an MEA client that can get real-time data stream from the MEAME server, and use this data to drive the LEDs.
    - This client will run on the PC/Raspberry Pi/Pioneer LX and communicate with the Arduino by serial. We can then:
      - Obtain MEA data with the PC -> convert raw MEA data into some LED control -> send these instructions by serial to Arduino -> Arduino updates the LEDs
    - Tip: use the arduino serialEvent() to listen to serial
- Obtain MEA recording and use the MEA data as input to drive the LEDs
- Modular design: In principle, the software and hardware setup should work on any LED box we create in the furture.

## Hardware
- Make connection panel
  - Make connectors for power supply (e.g. Mini-Fit / DC plug) so we can connect:
    - The 5V 10A PSU that powers the LEDs AND Arduino.
    - Connect to the Pioneer LX onboard battery
    - Connect to an external battery
  - USB serial connection (so the Arduino can be controlled by Pioneer LX, PC or Raspberry Pi)
- When prototyping is done, make Arduino based circuit into PCB:
  - Using a protoboard: https://www.youtube.com/watch?v=vMu1UjBxOiQ 
  - or using EDA software and getting the circuit manufactured:
    - https://en.wikipedia.org/wiki/Electronic_design_automation
    - https://en.wikipedia.org/wiki/Comparison_of_EDA_software
    - https://omegav.no/wiki/index.php/Print_PCB (Omega verskstedet)
    - http://www.electroschematics.com/2249/pcb-design-software/

## Documentation
- Update this wiki! (wiki documentation can be attached to final report)
- Complete hardware overview
- Building of the LED box can be taken from EiT report
- Complete software overview
- Purpose of the LED box
- Future ideas
- "How to" guide for using the LED box.
- The EiT reports should be used as inspiration, and one may borrow text from them (just specify where this is done). Please do not make the reader have to read those reports in addition to your report. Make your report complete. 
