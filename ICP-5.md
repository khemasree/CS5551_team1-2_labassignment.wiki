Member 1 Name: Sai Priyanka gurajada

Member 1 Id: 8

Member 1 wiki link:https://github.com/spriyankag/ICP-5/wiki/ICP-5

Member 2 Name: Hemasree Koganti

Member 2 Id: 11

1)Create App Id in google api and adde it to the google_maps_api.xml file.

2) Define the methods OnCreate() and OnMapReady() in mainActivity.java file.

3)In OnMapReady() method initialize the googlemap and location settings

4)Check for the location permissions in getLocationPermission(), and if user has permissions then get the current location using location manager

5)Create a marker and send the latitude and longitude details for showing the current location on  map
![](https://github.com/khemasree/CS5551_team1-2_labassignment/blob/master/ICP%205/Documentation/Code_snippet.PNG)

Output:
![](https://github.com/khemasree/CS5551_team1-2_labassignment/blob/master/ICP%205/Documentation/Output.PNG)

Reference:https://developers.google.com/maps/documentation/android-api/current-place-tutorial