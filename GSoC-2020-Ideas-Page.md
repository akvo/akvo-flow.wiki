# Frontend

## 

***

# Backend 
## Replace 

***

# Database
## Rewrite database layer to change from NoSQL to SQL database

***

# Android

## Idea: GPS Tracks
### Overview:
Our [data collection app](https://github.com/akvo/akvo-flow-mobile) features the possibility to define the [types of questions](https://akvoflow.supporthero.io/article/show/30111-question-types) that are asked.  The app UI then presents the user with a different interface for the user to enter a response accordingly.  One of the types of questions is a geoshape question, that enables a user to define points, lines or polygons based on the gps location of the devices.  These elements can represent for example, a specific water point, or a path or a plot of a farmer.  

When defining a polygon or line, the current functionality of the question requires the user to tap the screen whenever they want to mark a point on the map.  For a relatively small shape or line, this works ok, however for cases where the polygon requires users to record a distance that is say a few kilometers, this approach is no longer very user friendly.

### Aims:
* Enable recording a GPS track
* Enable modifying the GPS track in the map view

### Difficulty:
Hard

### Mentors: 
Valeria