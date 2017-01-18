If you are trying to debug issues in Portals-in-Polygons, thank you!

# Desktop Web Browser
## TypeError: L is not a constructor
If you have the browser console window open, the first time you click on one of the toolbox controls, you'll likely get a `TypeError: L is not a constructor' exception.  Click the resume execution button.  This is a well known error in IITC, apparently due to a symbol/name conflict between the stock Ingress Intel map code and the Leaflet module used by IITC.

## Logs
Currently, Portals-in-Polygons writes out much of the data it processes out to the console.  As such, this may be helpful in debugging issues.

For each processed polygon, circle, or line, you'll see the coordinates.  For example:
```
LayerNumber,LayerClassName,Lng(X),Lat(Y)
0,L.GeodesicCircle,-122.012104,37.567522523240555
0,L.GeodesicCircle,-122.01205237097254,37.56751984099452
...etc..
```

For each set of portals within the rectangular bounding box of a polygon or circle, you'll see the following:
```
Index,Title,GUID,Lng(X),Lat(Y),WindingNumber
265,"Jeanne Will Dedication Plaque",7e276c83ddf8410c8f4fcb500d7112a8.16,-122.139038,38.017922,1
270,"Amtrak Station Tower",ad06c74c2b0b4db3a6bbdc029c86f313.11,-122.138885,38.018987,0
287,"Martinez Troops in Transit Canteen",91388f50894344d2919a709caab278b4.16,-122.136754,38.018908,0
...etc...
```

