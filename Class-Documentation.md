The following list is a grouped alphabetical representation of all the classes used in the project. It contains information about what the class does, its attributes and methods, and its relations to other classes. 

# Data

## COMPort
A class to represent and manage a connection to an external device through a serial connection.

## SignalQuality
A class used as a measure of the quality of the signal between the GPS tracker and the ground station.

# Mapping

## FlightTrajectory

## GroupMapMarker
A subclass of `MapMarker` that represents a set of locations that all need to be rendered onto the map. This is used to model breadcrumbs of the rocket's trajectory during a flight so that the user of the application can get a sense of direction for the rocket's path.

## Map
Represents a relevant region of geographical data over which the user wants to track the rocket.

## MapMarker (Abstract)
Represents an arbitrary marker on a map that denotes a relevant position.

## Position
Represents a pair of longitude-latitude coordinates along with an altitude and timestamp. Represents a location where the rocket was present at the given timestamp.

## SingularMapMarker
A subclass of `MapMarker` that represents a singular location on the map. Typically used to model the location of the ground station computer on the map.

# UI
???