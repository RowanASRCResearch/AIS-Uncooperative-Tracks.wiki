#Premise#
A big problem in the maritime domain awareness community is the location of shipping and recreational boating traffic. With no reliable means of externally tracking these types of vessels, each platform reports its GPS location to the maritime Automatic Identification System (AIS). These AIS transmissions – while required by international law – are cooperative in nature.  There are many different reasons that an AIS feed for a vessel could be unintentionally lost: malfunction of equipment, loss of power, environmental conditions, a loss of signal between shore and vessel, a vessel sinking, etc. Another common reason is that the transmitter aboard the vessel can be switched off. This essentially removes the vessel’s location from the domain awareness picture, and without a way to re-establish the vessel’s position via radar, radio, or manual sighting, the vessel is essentially invisible.

#About#
This software uses an algorithm which determines the approximate location of a vessel that has experienced loss of signal (LOS). The algorithm developed is based on historical AIS data, accessed via the MMSI number of the ship. This java implementation produces a KML output containing elements, making up an area of prediction.  With the KML output file, the user can view the predicted area of missing vessels on either Google Earth or Google Maps.  This provides a simple way to view the output of the algorithm.

#How-to#
This 

#Documentation#
