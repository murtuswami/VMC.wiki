Virtual Marine Classroom (VMC)
---

_**Project Brief**_ - The objective of the VMC project is to create a cloud based platform to remotely control and view video streams from Under Water ROVs (UROVs). The primary outcome is to  allowing educators and students to interact with coastal marine ecosystems, using the open source VMC platform and open source UROvs, safely from a classroom or research setting. It is hoped that this platform will allow students and researchers to experience the marine world, observe it, interact with it, study it and build a better understanding of the marine environment at a global level. The system is being designed to be open source, so anyone with the right software and hardware configuration can connect their UROV to this platform and provide anyone from anywhere in the world a window into unique marine environments, without them having to leave their classes.



_**Wiki Objectives**_ - Welcome to the VMC wiki! This wiki outlines the goals, hardware and software architecture of the Virtual Marine Classroom, or VMC for short. VMC will enable students to remotely control an underwater ROV (UROV). We have chosen the open source [BlueROV](https://bluerobotics.com/)  platform.  You can access their github by clicking on this [link](https://github.com/bluerobotics).  

System Diagram
---


Conceptually, what we are trying to do is encapsulated in the following diagram:

![](https://github.com/hari-ramachandran/VMC/blob/main/docs/images/VMC%20-%20System%20Diagram.png)

_**System Narrative**_ - The diagram above outlines the basic hardware configuration of the Virtual Marine Classroom. The BlueROV comprises the following hardware systems:

* **6 Thrusters** - which are used to control the attitude and motion of the BlueROV.
* **6 ESC (Embedded Speed Controllers)** -  which are used to control thrusters. 
* **PixHawk controller** -  which contains the microcontroller, sensors and software to control the BlueROV. The PixHawk controller is actually a standard drone controller which runs the ArduSub (open source UROV) software. The PixHawk is crucial to keeping the UROV stable during operation.
* **BlueROV Camera** - The BlueROV camera are the eyes of the drone. It is controller directly by a RaspBerry Pi.
* **Raspberry Pi** - Is the other "brain" for the UROV. It is primarily used to control the communication with the surface, control the camera and communicates with the PixHawk through a software protocol called the MavLink protocol.
* **Falcon Tether Interface** -  This interface connects the BlueROV with the surface through a tether (which is a neutrally buoyant ethernet cable). This connects to the surface computer through an FTXI box, which then connects to the PC on the surface. Note, the FTXI is connected to the PC via USB.
**PC/4G Model** - Finally, the system is connected to a PC, running the ArduSub QgroundControl controller software, which allows the drone video stream to be viewed, and the drone to be controlled via a USB Logitech F310 gamepad. The PC forms the keyi nterface to the internet, via a 4G modem. Video from the BlueRov is received by the ArudSub Qgroundcontrol system, then streamed via GStreamer (or other appropriate software) schemes to a web app hosted in the cloud. This webapp is what will be used by students to view the video stream as well as eventually, control the UROV from their classroom.