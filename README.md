\# 5 V Synchronous Buck Converter (TPS54302DDCR)



A step-down (buck) switching regulator designed to produce a 5 V output, built around the Texas Instruments TPS54302DDCR and designed in KiCad 10.



\*\*Status:\*\* Design stage. Not yet fabricated or tested.



\## Motivation

This project is a long-term learning step toward building my own STM32-based flight controller. Through it, I aim to understand PCB layout, build design intuition, and gain hands-on experience in power supply design.



\## Design Approach

\- \*\*Datasheet:\*\* component selection and circuit design follow the \[TPS54302 datasheet](https://www.ti.com/lit/ds/symlink/tps54302.pdf).

\- \*\*Output voltage:\*\* the upper and lower feedback resistors were calculated using the datasheet's voltage divider equation:



&#x20; `VOUT = VREF × (1 + R\_UP / R\_DOWN)`, where `VREF = 0.596 V`



\- \*\*PCB layout:\*\* based on the datasheet layout guidelines and references from YouTube, including Phil's Lab and Predictable Designs (John Teel).



\## Schematic

!\[Schematic](images/schView.png)



\## PCB Layout

!\[PCB Layout](images/layoutView.png)



\## 3D View

!\[3D View](images/3dView.png)



\## Next Steps

\- \[ ] Design review

\- \[ ] Fabrication and assembly

\- \[ ] Measure output voltage, ripple, efficiency, and temperature



\## Author

M. Rohimil Hadi, D4 Electronics, PENS

