#Premise#
A big problem in the maritime domain awareness community is the location of shipping and recreational boating traffic. With no reliable means of externally tracking these types of vessels, each platform reports its GPS location to the maritime Automatic Identification System (AIS). These AIS transmissions – while required by international law – are cooperative in nature.  There are many different reasons that an AIS feed for a vessel could be unintentionally lost: malfunction of equipment, loss of power, environmental conditions, a loss of signal between shore and vessel, a vessel sinking, etc. Another common reason is that the transmitter aboard the vessel can be switched off. This essentially removes the vessel’s location from the domain awareness picture, and without a way to re-establish the vessel’s position via radar, radio, or manual sighting, the vessel is essentially invisible.

#About#
This software uses an algorithm which determines the approximate location of a vessel that has experienced loss of signal (LOS). The algorithm developed is based on historical AIS data, accessed via the MMSI number of the ship. This java implementation produces a KML output containing elements, making up an area of prediction.  With the KML output file, the user can view the predicted area of missing vessels on either Google Earth or Google Maps.  This provides a simple way to view the output of the algorithm.

This implementation also uses weather data in order to make the Area of Prediction more accurate. 

#The Use of Weather Data 
For calculating the weather data, we treated the wind and current effects as vectors that would effect the vessel's speed and direction.  Using vector addition, we added our randomly generated wind and current vectors together to get one vector that would be interacting with the vessel vector.  We then added that vector to the vessel vector itself to change the path of the vessel vector to one that would be reflected on the wind and current forces.  If wind and current vectors could be accurately measured, then accuracy would be greatly increased for the algorithm.

#Set Up
* View the Read me by clicking [HERE](https://github.com/RowanASRCResearch/AIS-Uncooperative-Tracks/blob/dev/README.md)


#How-to#
Using this program is as easy as running it on the command line. It requires the four(4) following arguments:
 
1. The MMSI Number 

2. The amount of time after LOW in minutes

3. either a 0 (for polygon) or 1 (for collection of paths) **[optional]**

4. file path containing weather vector information for the area where the algorithm will be run **[optional]**

Command Format:          **[MMSI #][time][1 or 0][file path]**

Command Example:         **244790009 13 0 '/stuff/buoys.txt'**



# Visual Output#
![Area of Prediction](https://drive.google.com/open?id=0B_CNWuNcpcEHSWNmWTVveUNiUWM)


#Documentation#

**Fasade Package**

1. class AisDatabaseFasade

     * This class facilitates communication with the local database using methods calls and arguments rather than sql commands. 

**Gathering.Wind Package**

1. ApiFascade 

     * This Class is a facade that allows user to get the result from an NOA API call by specifying the Station ID number and the to & from date it returns a station object containing the 's' and 'd' values form the specified station for the specified date

2. RadiusGenerator 

     * This class takes coordinates and a distance as input and returns a list of points making up a circle of the specified radius

3. Station

     * station objects used to hold station information

 

**Prediction Package**

1. GeoVector

* This class defines what a vector is, either based upon speed and angle, or x-coordinate and y-coordinates. This class also handles the vector addition to create a new GeoVector upon completion.

2. Main

* This method runs all of the other classes method in the appropriate order given the arguments inputted. 

3. PathPredictor 

* This class is responsible for calculating the trajectory of a vessel going at a certain speed on the ocean and show how said trajectory is affected by currents and winds using data pulled from buoy stations

4. Point 

* A lat-long object. 

5. Port 

* A port object holding information about a specific port 

**IO Package**

1. KMLBuilder

* This class is a generates a kml file using a string as an input.