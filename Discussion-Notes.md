# Design Meeting I - Feb 10th, 2023
Formalized a set of (tentative) requirements that StarrTracker needs to satisfy before it is considered "complete":
1. The software must be able to track the location of rockets using a GPS transmitter with sufficient accuracy.
2. The software must be able to store data about the rocket's flight and export it for archival and post-processing purposes.
3. The software must be able to control the GPS frequency used by the GPS transmitter so that it can operate at different frequencies between runs.
4. The software must be able to set the ID of the GPS tracker (?)

![20230210_193113](https://user-images.githubusercontent.com/56177399/218337187-4b53e524-1de7-4f57-806f-fc7249eb973b.jpg)

Below is an abstract description of a software architecture we intend to use for the design of StarrTracker. The current intent for the software is to write the software in C++ due to its speed. Given that the CPU resources of the ground station are limited, we should attempt to minimize resource cost so that the system can perform other functions simultaneously if necessary. The interface is planned to be written in Qt due to the convenient workflow of Qt (specifically using Qt Designer), support for map UI elements and available community support online.

![20230210_193117](https://user-images.githubusercontent.com/56177399/218337191-03ad1de7-bb94-44fb-b99e-fb889fa106ce.jpg)

Below is a pseudo-CRC/UML diagram describing a handful of the classes needed to model the software and their connections to each other. Each class is described with a couple of its attributes, such as the data it contains or the functionality it performs. A clearer diagram will be produced in the future.

![20230210_193122](https://user-images.githubusercontent.com/56177399/218337193-9264bcc0-2c5e-4295-b5f2-e21b0653a2f8.jpg)

**CRC Transcription**:
- Position
  - Longitude
  - Latitude
  - Altitude
  - Timestamp
- FlightTrajectory
  - Array of Positions
- Map
  - Region of geographical data
  - Rocket position
  - Ground station position
- MapMarker
  - Position
  - How/what to render
  - *NOTE: Will probably need to be subdivided into two categories: singular markers and group markers*
- BreadcrumbMarker
  - Multiple ordered positions
  - How to render them all
- COMPort
  - Serial connection to tracker
- DataFrame
  - All the data the GPS transmits in 1 cycle
- SignalQuality
  - Measure of signal quality
  - Analyze?
- ExportModule
  - Turns FlightTrajectory into file (.xlsx, .json)
  - *NOTE: Should also add .csv support too maybe*
